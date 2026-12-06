# GHIL 人物素材提取工作流 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在不覆盖现有工作流和正式素材的前提下，实现支持写实/二次元、服装/发型/头像/DWPose 任意多选、按分类规范化及可靠入库的 GHIL 人物素材提取工作流。

**Architecture:** 先用独立 Python 函数和单元测试建立分类规格、图像规范化及入库扩展，再注册节点并完成前端分类联动。工作流采用共享 SAM3 单人预检和单次 VLM 元数据识别，四条分组独立执行；AI 补全作为默认关闭的惰性局部处理分支。

**Tech Stack:** Python 3.13、ComfyUI V3 `comfy_api.latest.IO`、PyTorch、Pillow、NumPy、pytest、ComfyUI 前端 JavaScript、SAM3、Segformer/LIP、DWPose、llama.cpp VLM、Qwen Image 2.1 Turbo。

设计依据：`workflow/workflow_json/自建工作流/构建方案/2026-11-28-GHIL人物素材提取工作流-design.md`

## Global Constraints

- 不修改或覆盖 `custom_nodes/Goohai-ImageLibrary-Comfyui/workflow/GHIL写实素材提取套装.json`。
- 不新增 Python 或 JavaScript 依赖，不修改 `requirements.txt`。
- 不在插件中增加任何主动互联网请求；模型下载必须由用户单独明确授权。
- 新工作流只写入 `workflow/workflow_json/自建工作流/GHIL人物素材提取_写实与二次元.json`。
- 默认入库分类统一为所属类型的 `待复核`，验收分类使用 `_验收_服装`、`_验收_发型`、`_验收_人像`、`_验收_姿势`；验收前确认这些目录不存在，结束后只清理本次创建的验收数据。
- 原图始终只读；画幅适配只能等比缩放和补边，不能拉伸或为凑比例裁掉目标。
- 禁用分支通过 `Fast Groups Muter (rgthree)` 静音整个组；AI 旁路使用真实惰性 Switch，并通过 `executing` 事件验证。
- 新增入库参数必须位于参数列表末尾且有默认值，旧工作流行为不变。
- 保留现有 GHIL 路径约束、类型内 ID 唯一、JSON 为数据来源和损坏索引明确报错的行为。
- 测试使用 `./venv/Scripts/python.exe -m pytest`，运行目录为 ComfyUI 根目录。
- 每个任务结束后只报告变更和测试结果；不执行 `git commit`，除非用户之后明确要求提交。

## File Structure

- Create `custom_nodes/Goohai-ImageLibrary-Comfyui/material.py`：分类规格读取、规格校验、图像规范化、质量报告及两个 V3 节点。
- Modify `custom_nodes/Goohai-ImageLibrary-Comfyui/catalog.py`：扩展 `import_material` 的姿势视角和 AI 补全元数据。
- Modify `custom_nodes/Goohai-ImageLibrary-Comfyui/__init__.py`：注册辅助节点，扩展现有入库节点。
- Modify `custom_nodes/Goohai-ImageLibrary-Comfyui/web/import.js`：让入库节点和分类规格节点共用分类联动。
- Modify `custom_nodes/Goohai-ImageLibrary-Comfyui/web/ghil.js`：挂接新增规格节点。
- Modify `custom_nodes/Goohai-ImageLibrary-Comfyui/README.md`：记录新节点、分类配置、默认待复核行为和验收后的使用方式。
- Create `tests-unit/goohai_image_library_test/conftest.py`：在不执行插件 `__init__.py` 的情况下加载 GHIL 模块。
- Create `tests-unit/goohai_image_library_test/test_material.py`：分类规格、规范化及质量检查测试。
- Create `tests-unit/goohai_image_library_test/test_import_material.py`：入库扩展和旧默认行为测试。
- Create `workflow/workflow_json/自建工作流/GHIL人物素材提取_写实与二次元.json`：最终工作流。

---

### Task 1: 分类规格读取与校验

**Files:**
- Create: `custom_nodes/Goohai-ImageLibrary-Comfyui/material.py`
- Create: `tests-unit/goohai_image_library_test/conftest.py`
- Create: `tests-unit/goohai_image_library_test/test_material.py`

**Interfaces:**
- Consumes: `catalog.LIBRARY`、`catalog.TYPES`、`catalog.clean_category(category)`。
- Produces: `DEFAULT_PROFILES`、`PROFILE_TYPE`、`get_material_profile(label: str, category: str, overrides: dict | None = None) -> dict`。

- [ ] **Step 1: 建立模块加载 fixture 和失败测试**

`conftest.py` 使用包名占位但不执行插件入口，避免加载 `server.py`：

```python
import importlib.util
import sys
from pathlib import Path
from types import ModuleType

import pytest

PLUGIN = Path(__file__).resolve().parents[2] / "custom_nodes" / "Goohai-ImageLibrary-Comfyui"
PACKAGE = "_ghil_image_library_test"


def load_ghil_module(name):
    if PACKAGE not in sys.modules:
        package = ModuleType(PACKAGE)
        package.__path__ = [str(PLUGIN)]
        sys.modules[PACKAGE] = package
    qualified = f"{PACKAGE}.{name}"
    if qualified not in sys.modules:
        spec = importlib.util.spec_from_file_location(qualified, PLUGIN / f"{name}.py")
        module = importlib.util.module_from_spec(spec)
        sys.modules[qualified] = module
        spec.loader.exec_module(module)
    return sys.modules[qualified]


@pytest.fixture
def material():
    return load_ghil_module("material")


@pytest.fixture
def catalog():
    return load_ghil_module("catalog")
```

首批测试：

```python
import json

import pytest


def test_profile_uses_type_default(material, tmp_path, monkeypatch):
    monkeypatch.setattr(material, "LIBRARY", tmp_path / "GHIL")
    profile = material.get_material_profile("服装", "新分类")
    assert profile["width"] == 1152
    assert profile["height"] == 1536
    assert profile["background"] == "transparent"
    assert profile["crop_mode"] == "mask"


def test_profile_category_override(material, tmp_path, monkeypatch):
    root = tmp_path / "GHIL"
    config = root / "my" / "category_profiles.json"
    config.parent.mkdir(parents=True)
    config.write_text(json.dumps({"overrides": {"服装/汉服_三视图": {"width": 1536, "height": 864}}}), encoding="utf-8")
    monkeypatch.setattr(material, "LIBRARY", root)
    profile = material.get_material_profile("服装", "汉服_三视图")
    assert (profile["width"], profile["height"]) == (1536, 864)


def test_profile_rejects_invalid_json(material, tmp_path, monkeypatch):
    root = tmp_path / "GHIL"
    config = root / "my" / "category_profiles.json"
    config.parent.mkdir(parents=True)
    config.write_text("{broken", encoding="utf-8")
    monkeypatch.setattr(material, "LIBRARY", root)
    with pytest.raises(ValueError, match="category_profiles.json"):
        material.get_material_profile("服装", "汉服")
```

- [ ] **Step 2: 运行测试并确认因实现缺失而失败**

Run:

```bash
./venv/Scripts/python.exe -m pytest tests-unit/goohai_image_library_test/test_material.py -v
```

Expected: FAIL，错误指向 `material.py` 不存在，而不是 fixture 路径或依赖错误。

- [ ] **Step 3: 实现默认配置和配置合并**

`material.py` 至少包含以下明确默认值和接口：

```python
import json
from pathlib import Path

from comfy_api.latest import IO

from .catalog import LIBRARY, TYPES, clean_category

PROFILE_TYPE = IO.Custom("GHIL_MATERIAL_PROFILE")
DEFAULT_PROFILES = {
    "服装": {"width": 1152, "height": 1536, "background": "transparent", "margin": 0.06, "crop_mode": "mask", "include_accessories": False},
    "发型": {"width": 1152, "height": 1536, "background": "transparent", "margin": 0.08, "crop_mode": "mask", "keep_headwear": True},
    "人像": {"width": 1152, "height": 1536, "background": "#FFFFFF", "margin": 0.05, "crop_mode": "head_shoulders"},
    "姿势": {"width": 1152, "height": 1536, "background": "#000000", "margin": 0.04, "crop_mode": "bbox"},
}


def get_material_profile(label, category, overrides=None):
    if label not in TYPES:
        raise ValueError("类型必须为服装、姿势、发型、人像")
    category = clean_category(category)
    path = LIBRARY / "my" / "category_profiles.json"
    payload = {}
    if path.is_file():
        try:
            payload = json.loads(path.read_text(encoding="utf-8"))
        except (OSError, ValueError) as exc:
            raise ValueError(f"分类配置 category_profiles.json 无效：{exc}") from exc
    if not isinstance(payload, dict):
        raise ValueError("category_profiles.json 必须是 JSON 对象")
    profile = dict(DEFAULT_PROFILES[label])
    profile.update(payload.get("defaults", {}).get(label, {}))
    profile.update(payload.get("overrides", {}).get(f"{label}/{category}", {}))
    profile.update(overrides or {})
    if not isinstance(profile["width"], int) or not 64 <= profile["width"] <= 4096:
        raise ValueError("分类画布宽度必须为 64–4096 的整数")
    if not isinstance(profile["height"], int) or not 64 <= profile["height"] <= 4096:
        raise ValueError("分类画布高度必须为 64–4096 的整数")
    if not isinstance(profile["margin"], (int, float)) or not 0 <= profile["margin"] <= 0.4:
        raise ValueError("分类边距必须在 0–0.4 之间")
    if profile["background"] != "transparent" and (not isinstance(profile["background"], str) or len(profile["background"]) != 7 or not profile["background"].startswith("#")):
        raise ValueError("背景必须为 transparent 或 #RRGGBB")
    profile["type"] = label
    profile["category"] = category
    return profile
```

`crop_mode` 只允许 `mask`、`bbox`、`head_shoulders`；在返回前增加明确的枚举校验。配置文件中的 `defaults` 和 `overrides` 必须为对象，避免列表导致不清晰的合并异常。

- [ ] **Step 4: 运行测试并检查语法**

Run:

```bash
./venv/Scripts/python.exe -m pytest tests-unit/goohai_image_library_test/test_material.py -v
./venv/Scripts/python.exe -m py_compile custom_nodes/Goohai-ImageLibrary-Comfyui/material.py
```

Expected: 3 项测试 PASS，编译无输出。

- [ ] **Step 5: 检查点**

Run `git status --short`，确认只新增本任务文件；不提交。

---

### Task 2: 图像规范化与质量报告

**Files:**
- Modify: `custom_nodes/Goohai-ImageLibrary-Comfyui/material.py`
- Modify: `tests-unit/goohai_image_library_test/test_material.py`

**Interfaces:**
- Consumes: Task 1 的 `get_material_profile` 返回字典。
- Produces: `normalize_material(image, profile, mask=None, bbox=None, context_mask=None, allow_upscale=False) -> tuple[torch.Tensor, dict, bool]`；图像布局保持 ComfyUI `B×H×W×C`。

- [ ] **Step 1: 添加等比缩放、禁止放大、透明通道和空遮罩测试**

```python
import torch


def test_normalize_preserves_aspect_and_alpha(material):
    image = torch.zeros((1, 100, 200, 4), dtype=torch.float32)
    image[..., :3] = 0.5
    image[..., 3] = 1
    mask = torch.ones((1, 100, 200), dtype=torch.float32)
    profile = {"width": 200, "height": 200, "background": "transparent", "margin": 0.0, "crop_mode": "mask"}
    output, report, passed = material.normalize_material(image, profile, mask=mask)
    assert output.shape == (1, 200, 200, 4)
    assert passed is True
    assert report["content_size"] == (200, 100)
    assert output[0, :50, :, 3].max().item() == 0
    assert output[0, 50:150, :, 3].min().item() == 1


def test_normalize_does_not_upscale_small_source(material):
    image = torch.ones((1, 100, 100, 3), dtype=torch.float32)
    profile = {"width": 200, "height": 200, "background": "#FFFFFF", "margin": 0.0, "crop_mode": "bbox"}
    output, report, passed = material.normalize_material(image, profile, bbox={"x": 0, "y": 0, "width": 100, "height": 100})
    assert passed is True
    assert report["content_size"] == (100, 100)


def test_empty_mask_fails_without_raising(material):
    image = torch.ones((1, 100, 100, 3), dtype=torch.float32)
    profile = {"width": 100, "height": 100, "background": "#FFFFFF", "margin": 0.0, "crop_mode": "mask"}
    output, report, passed = material.normalize_material(image, profile, mask=torch.zeros((1, 100, 100)))
    assert output.shape == (1, 100, 100, 3)
    assert passed is False
    assert report["reason"] == "空遮罩"
```

- [ ] **Step 2: 确认新测试失败**

Run:

```bash
./venv/Scripts/python.exe -m pytest tests-unit/goohai_image_library_test/test_material.py -v
```

Expected: 新测试因 `normalize_material` 不存在而 FAIL，Task 1 测试仍 PASS。

- [ ] **Step 3: 实现 BBOX 解析、头像构图和画布适配**

实现规则必须固定为：

1. `mask` 提供时，以 `mask > 0.5` 的边界为内容框；空遮罩返回原图、`passed=False` 和中文原因。
2. 未提供 mask 时，接受单个 BBOX、单帧 BBOX 列表或 `{"x","y","width","height"}`；坐标按源图像素解释并钳制到画面。
3. `head_shoulders` 使用人脸框为锚点，并合并 `context_mask` 的头发外轮廓；向下扩展约 2 个人脸高度，向上至少保留 1 个人脸高度，宽度至少为 3 个人脸宽度，再按分类比例扩展而不是裁切。
4. 内容框确定后，目标可用区域为 `(W × (1 - 2 × margin), H × (1 - 2 × margin))`。
5. 缩放系数为 `min(available_w / crop_w, available_h / crop_h)`；`allow_upscale=False` 时再与 1 取最小值。
6. 使用 `comfy.utils.common_upscale` 做 Lanczos 等比缩放，使用输入的 device/dtype 创建画布。
7. 透明背景创建四通道零画布；纯色背景解析 `#RRGGBB` 并创建对应 RGB/RGBA 画布。
8. 报告至少包含 `source_size`、`output_size`、`content_size`、`coverage`、`touches_source_edge`、`reason`。空遮罩是失败；触边和低清晰度只记录，是否阻断由工作流质量开关决定。

核心尺寸计算应直接写成 Python 数值逻辑：

```python
scale = min(available_w / crop_w, available_h / crop_h)
if not allow_upscale:
    scale = min(scale, 1.0)
content_w = max(1, round(crop_w * scale))
content_h = max(1, round(crop_h * scale))
left = (profile["width"] - content_w) // 2
top = (profile["height"] - content_h) // 2
report = {
    "source_size": (source_w, source_h),
    "output_size": (profile["width"], profile["height"]),
    "content_size": (content_w, content_h),
    "coverage": round(content_w * content_h / (profile["width"] * profile["height"]), 4),
    "touches_source_edge": touches_edge,
    "reason": "",
}
```

- [ ] **Step 4: 运行全部 GHIL 测试**

Run:

```bash
./venv/Scripts/python.exe -m pytest tests-unit/goohai_image_library_test -v
```

Expected: 全部 PASS。

- [ ] **Step 5: 检查点**

检查输出图像的 shape、Alpha 和报告值，不只检查函数能否导入；不提交。

---

### Task 3: 向后兼容地扩展素材入库

**Files:**
- Modify: `custom_nodes/Goohai-ImageLibrary-Comfyui/catalog.py:347-403`
- Modify: `custom_nodes/Goohai-ImageLibrary-Comfyui/__init__.py:201-236`
- Create: `tests-unit/goohai_image_library_test/test_import_material.py`

**Interfaces:**
- Consumes: 现有 `import_material(label, category, frames, title, keywords, english)` 调用契约。
- Produces: 在末尾追加 `angle=""`、`ai_completed=False`；节点追加 `enabled=True`、`angle=""`、`ai_completed=False`。

- [ ] **Step 1: 添加姿势视角、AI 标记和旧默认值测试**

```python
import json
from PIL import Image


def read_one_record(root, label, category):
    path = root / "my" / label / category / "data" / f"{category}.json"
    return json.loads(path.read_text(encoding="utf-8"))[0]


def test_import_pose_angle_and_ai_flag(catalog, tmp_path, monkeypatch):
    monkeypatch.setattr(catalog, "LIBRARY", tmp_path / "GHIL")
    ids = catalog.import_material("姿势", "_验收_姿势", [Image.new("RGB", (64, 96), "black")], "侧坐", ["坐姿"], "side view", angle="侧面", ai_completed=True)
    record = read_one_record(tmp_path / "GHIL", "姿势", "_验收_姿势")
    assert ids == ["侧坐"]
    assert record["角度"] == "侧面"
    assert record["AI补全"] is True


def test_import_keeps_legacy_pose_default(catalog, tmp_path, monkeypatch):
    monkeypatch.setattr(catalog, "LIBRARY", tmp_path / "GHIL")
    catalog.import_material("姿势", "_验收_姿势", [Image.new("RGB", (64, 96), "black")])
    record = read_one_record(tmp_path / "GHIL", "姿势", "_验收_姿势")
    assert record["角度"] == "正面"
    assert "AI补全" not in record
```

- [ ] **Step 2: 确认新参数测试失败**

Run:

```bash
./venv/Scripts/python.exe -m pytest tests-unit/goohai_image_library_test/test_import_material.py -v
```

Expected: FAIL，错误为 `import_material` 不接受 `angle` 或 `ai_completed`。

- [ ] **Step 3: 扩展 catalog 写入逻辑**

将函数签名改为：

```python
def import_material(label, category, frames, title="", keywords=(), english="", angle="", ai_completed=False):
```

姿势记录中的角度使用：

```python
"角度": angle.strip() or "正面"
```

在追加记录前统一执行：

```python
if ai_completed:
    record["AI补全"] = True
```

不要在 `ai_completed=False` 时写入假值字段，保持现有索引简洁。

- [ ] **Step 4: 扩展节点输入和禁用行为**

在 `GoohaiImportMaterial.define_schema` 的现有输入末尾追加：

```python
IO.Boolean.Input("enabled", display_name="允许入库", default=True, optional=True, socketless=True),
IO.String.Input("angle", display_name="姿势视角", default="", optional=True, tooltip="仅姿势使用；留空保持默认正面"),
IO.Boolean.Input("ai_completed", display_name="已 AI 补全", default=False, optional=True, socketless=True),
```

`validate_inputs` 和 `execute` 的末尾同步追加同名默认参数。禁用时先返回，不转换图像、不读取或写入索引：

```python
words = [word.strip() for word in re.split("[,，]", keywords) if word.strip()]
if not enabled:
    return IO.NodeOutput("", " ".join(words))
```

`validate_inputs` 在 `enabled=False` 时直接返回 `True`。启用时保持原有分类校验，并把 `angle.strip()`、`ai_completed` 传给 `import_material`。

- [ ] **Step 5: 运行测试和旧工作流回归**

Run:

```bash
./venv/Scripts/python.exe -m pytest tests-unit/goohai_image_library_test -v
./venv/Scripts/python.exe "C:/Users/jacky/.kimi-code/skills/comfyui-workflow-craft/scripts/analyze_workflow.py" "custom_nodes/Goohai-ImageLibrary-Comfyui/workflow/GHIL写实素材提取套装.json"
```

Expected: 新测试及 Task 1–2 测试全部 PASS；旧工作流仍可分析且原节点参数未被改写。

- [ ] **Step 6: 检查点**

检查 `catalog.py` 的旧调用位置，确认除新节点外没有调用方被迫增加参数；不提交。

---

### Task 4: 注册辅助节点并完成前端分类联动

**Files:**
- Modify: `custom_nodes/Goohai-ImageLibrary-Comfyui/material.py`
- Modify: `custom_nodes/Goohai-ImageLibrary-Comfyui/__init__.py:20,239-245`
- Modify: `custom_nodes/Goohai-ImageLibrary-Comfyui/web/import.js`
- Modify: `custom_nodes/Goohai-ImageLibrary-Comfyui/web/ghil.js:3,193-204`

**Interfaces:**
- Consumes: Task 1–2 的两个 Python 函数和 Task 3 的入库节点。
- Produces: `GoohaiMaterialProfile`、`GoohaiMaterialNormalize` 两个运行时节点；规格输出类型为 `GHIL_MATERIAL_PROFILE`。

- [ ] **Step 1: 定义两个 V3 节点**

`GoohaiMaterialProfile` 的输入为 `image_type`、`category`，以及可选的 `width=0`、`height=0`、`margin=-1`、`background=""`。零值和空字符串表示不覆盖配置。`execute` 只把实际覆盖项组成字典传给 `get_material_profile`，输出 `PROFILE_TYPE` 和配置摘要字符串。

`GoohaiMaterialNormalize` 的输入：

```python
IO.Image.Input("image"),
PROFILE_TYPE.Input("profile"),
IO.Mask.Input("mask", optional=True),
IO.BoundingBox.Input("bbox", optional=True),
IO.Mask.Input("context_mask", optional=True),
IO.Boolean.Input("allow_upscale", display_name="允许放大小图", default=False, optional=True, socketless=True),
```

输出为 `IMAGE`、字符串 `quality_report` 和布尔 `passed`。`execute` 调用 Task 2 函数，报告使用 `json.dumps(report, ensure_ascii=False)`。

- [ ] **Step 2: 注册节点**

在 `__init__.py` 模块作用域导入两个类，并把扩展列表改为：

```python
return [GoohaiImageLibrary, GoohaiImportMaterial, GoohaiMaterialProfile, GoohaiMaterialNormalize]
```

- [ ] **Step 3: 复用分类下拉逻辑**

将 `attachImportCategories` 重命名为 `attachCategoryPicker`，保留现有“＋ 新建分类…”和类型切换保护，不复制第二份实现。`ghil.js` 的挂接条件改为：

```javascript
if (["GoohaiImportMaterial", "GoohaiMaterialProfile"].includes(nodeData.name)) {
  const created = nodeType.prototype.onNodeCreated;
  nodeType.prototype.onNodeCreated = function () {
    created?.apply(this, arguments);
    attachCategoryPicker(this);
  };
  return;
}
```

同步更新 `ghil.js` 顶部的导入名称。

- [ ] **Step 4: 验证运行时 schema 和前端交互**

启动本地 ComfyUI，使用以下标准路由查询两个新节点和扩展后的入库节点：

```bash
curl -fsS "http://127.0.0.1:8188/object_info/GoohaiMaterialProfile"
curl -fsS "http://127.0.0.1:8188/object_info/GoohaiMaterialNormalize"
curl -fsS "http://127.0.0.1:8188/object_info/GoohaiImportMaterial"
```

Expected: 两个新节点存在；入库节点包含 `enabled`、`angle`、`ai_completed`，默认值分别为 `true`、空字符串、`false`。

在浏览器 Ctrl+F5 后验证：两个带分类的节点都随类型刷新分类；选择新建分类时出现文本框；规格节点对新分类继承类型默认值。

- [ ] **Step 5: 检查点**

关闭本次启动的临时服务；不提交。

---

### Task 5: 模型门槛、共享预检和元数据主链

**Files:**
- Create: `workflow/workflow_json/自建工作流/GHIL人物素材提取_写实与二次元.json`

**Interfaces:**
- Consumes: Task 4 的运行时节点的 `GHIL_MATERIAL_PROFILE` 和 `passed`。
- Produces: 工作流级 `single_person: BOOLEAN`、`style: STRING`，以及 `costume.*`、`hair.*`、`portrait.*`、`pose.*` 元数据字段。

- [ ] **Step 1: 核查模型并停在授权门槛**

Run:

```bash
./venv/Scripts/python.exe -c 'from pathlib import Path; root=Path("models"); names=("yolox_l.onnx","dw-ll_ucoco_384_bs5.torchscript.pt"); print({name:[str(p) for p in root.rglob(name)] for name in names}); print("SAM3 candidates:", [str(p) for p in (root/"checkpoints").glob("*sam3*")])'
```

同时核查 SAM3/SAM3.1 检查点和 AnimeFace 权重。若 SAM3 或 DWPose 权重仍缺失，明确告知用户缺失文件、用途和体积来源；只有用户明确同意后才下载指定模型，不运行自动下载节点。

- [ ] **Step 2: 核对实际节点契约**

从 `/object_info` 核对 `SAM3_Detect`、`DWPreprocessor`、`easy humanSegmentation`、`LazySwitchKJ`、`ComfyAndNode`、`CR Text List To String`、`easy stringJoinLines` 的输入输出。重点确认 SAM3 的 `individual_masks=True` 和 BBOX 输出结构，不能凭节点名称猜接口。

- [ ] **Step 3: 创建工作流骨架**

创建标题 `▶GHIL-人物素材提取-写实与二次元`，设置模型加载、输入与预检、共享元数据、服装、发型、头像、姿势、入库预览分组。

共享链路固定为：

```text
LoadImage
  → CLIPTextEncode(person:16)
  → SAM3_Detect(threshold=0.5, refine_iterations=2, individual_masks=True)
  → easy lengthAnything
  → easy compare(a == b, b=1)
  → single_person
```

`person:16` 使用 SAM3 文本解析器的 `:N` 语法，将单类最大检测数从默认 1 提高到 16，否则多人图会被误裁成只有一个结果。`single_person` 后续通过 `ComfyAndNode` 与每个分支的 `passed` 合并后连接 `enabled`。零人和多人仍允许显示检测预览，但所有入库节点均为禁用。

添加 `自动 / 写实 / 二次元` 控制：手动模式非 `自动` 时使用手动值，否则使用 VLM 的 `style`；先把手动 `写实` 映射为 `realistic`、手动 `二次元` 映射为 `anime`，再用惰性 Switch 选择字符串，最后用 `easy compare(a == b, b="anime")` 得到 `is_anime`。

- [ ] **Step 4: 配置单次 VLM 元数据识别**

使用本机 Qwen3.5-4B 和 mmproj，`max_frames=1`、`max_size=512`、固定种子。原始人物图经分析副本输入，不使用去背图。

自定义指令固定为：

```text
分析这张单人物图片，严格输出一个 JSON 对象，不要输出 Markdown 或其他文字。结构如下：
{"style":"realistic或anime","costume":{"title":"8字以内","keywords":["8到14个中文词"],"english_keywords":"英文逗号分隔"},"hair":{"title":"8字以内","keywords":["8到14个中文词"],"english_keywords":"英文逗号分隔"},"portrait":{"title":"8字以内","keywords":["8到14个中文词"],"english_keywords":"英文逗号分隔"},"pose":{"title":"8字以内","keywords":["8到14个中文词"],"english_keywords":"英文逗号分隔","angle":"正面/侧面/背面/俯视/仰视/未知","shot":"全身/半身/特写"}}
服装描述形制、颜色、纹样、材质和风格；发型描述发色、长度、卷度和造型；人像描述脸型、五官、表情、妆容和气质；姿势描述动作、体态、朝向和手脚位置。看不清的属性省略，不要猜测。
```

用 `parse_json_node` 的点路径读取字段，例如 `costume.title`、`costume.keywords`、`pose.angle`。关键词数组依次经过 `CR Text List To String` 和 `easy stringJoinLines(delimiter=",")`，再接现有入库关键词输入。每个字段旁提供用户覆盖值，非空覆盖值优先。

- [ ] **Step 5: 验证零人、单人和多人预检**

单人写实输入使用 `input/krea2_test_input.png`，单人二次元输入使用 `input/fulilian_test.jpeg`。零人输入使用不含人物的本地图片。

多人测试图由同一单人图临时拼接生成：

```bash
./venv/Scripts/python.exe -c 'from PIL import Image; im=Image.open("input/krea2_test_input.png").convert("RGB"); out=Image.new("RGB",(im.width*2,im.height)); out.paste(im,(0,0)); out.paste(im,(im.width,0)); out.save("temp/ghil_multi_test.png")'
```

Expected: 单人图 `single_person=True`；零人和拼接多人图为 `False`；没有任何入库文件。测试后删除 `temp/ghil_multi_test.png`。

- [ ] **Step 6: 检查点**

保存骨架工作流；确认未包含任何正式分类写入；不提交。

---

### Task 6: 接入 DWPose 姿势垂直切片

**Files:**
- Modify: `workflow/workflow_json/自建工作流/GHIL人物素材提取_写实与二次元.json`

**Interfaces:**
- Consumes: `single_person`、`pose.title`、`pose.keywords`、`pose.english_keywords`、`pose.angle`、`pose.shot`。
- Produces: 可独立启用的 `提取-姿势-DWPose` 组，输出骨架 IMAGE、质量报告和入库 ID。

- [ ] **Step 1: 配置 DWPose 和分类规格**

添加 `DWPreprocessor`：`detect_body=enable`、`detect_hand=enable`、`detect_face=enable`、`resolution=1024`，模型使用已核查的 YOLOX 和 DWPose 权重。

添加 `GoohaiMaterialProfile`：类型 `姿势`，分类默认 `待复核`；DWPose 黑底，3:4。骨架图和人物 BBOX 进入 `GoohaiMaterialNormalize`，`crop_mode` 来自规格，禁止为全身姿势裁掉手脚。

- [ ] **Step 2: 接入质量控制和入库**

将 `single_person` 与 `passed` 接入 `ComfyAndNode`，输出接 `GoohaiImportMaterial.enabled`。入库类型为 `姿势`，分类默认 `待复核`，`angle` 使用用户覆盖或 VLM 结果，空视角在最终入库前规范为 `未知`。

添加骨架预览、质量报告和最终元数据预览。将整组加入 `Fast Groups Muter (rgthree)`，默认状态在交付图中为关闭。

- [ ] **Step 3: 执行全身、半身和特写验收**

使用 `input/krea2_test_input.png` 测半身/手部，使用一张本地全身人物图测全身，使用 `input/flux3_test_input.png` 测侧面头肩。若没有全身输入，使用用户提供的全身图，不用半身图冒充全身验收。

Expected: 骨架非空、身体关键点位置合理；半身不因缺脚而失败；侧面记录为侧面或未知而非强制正面。

- [ ] **Step 4: 验证开关和入库三件套**

分别在组关闭和开启时运行，记录 `executing` 节点。关闭时 DWPose 和入库均不执行；开启且质检通过时只写目标分类。

检查 `img/*.png`、`thumbs/*.webp`、`data/待复核.json` 的 ID、路径、宽高比一致。正式测试写入使用 `_验收_姿势`，通过后再以最终交付 JSON 的 `待复核` 配置执行一次。

- [ ] **Step 5: 检查点**

不提交；保留验收图片供后续总验收，最后统一清理。

---

### Task 7: 接入写实服装、发型和头肩头像

**Files:**
- Modify: `workflow/workflow_json/自建工作流/GHIL人物素材提取_写实与二次元.json`
- Modify: `custom_nodes/Goohai-ImageLibrary-Comfyui/material.py`（仅在真实头像构图测试暴露坐标问题时修正）

**Interfaces:**
- Consumes: 共享原图、人物 BBOX、`single_person` 及三组元数据。
- Produces: 三个独立分组，各输出规范化 IMAGE、质量报告和入库 ID。

- [ ] **Step 1: 配置写实服装分支**

`easy humanSegmentation` 使用 `segformer_b3_clothes`、`confidence=0.4`，组件选择上装、连衣裙、裤装、裙装、腰带和围巾；不包含头发、脸、鞋和包。

服装遮罩进入 `GoohaiMaterialNormalize` 的 `mask` 输入，规格类型为 `服装`、默认分类 `待复核`。输出透明 PNG；遮罩为空时 `passed=False`，入库禁用。

- [ ] **Step 2: 配置写实发型分支**

`easy humanSegmentation` 使用 `human_parsing_lip`、组件 `2`（hair）。发型规格类型为 `发型`、默认分类 `待复核`，透明背景、完整发丝边界和分类边距。

VLM 关键词仍来自原始人物图。检查长发是否被截断、脸部是否误入选区、碎发边缘是否存在明显白边。

- [ ] **Step 3: 配置写实头像分支**

分别生成 face（LIP 组件 `13`）和 hair（LIP 组件 `2`）遮罩。face 遮罩作为定位区域，hair 遮罩接 `context_mask`，规格 `crop_mode=head_shoulders`。

确认输出包含完整头顶、双耳、颈部及肩部到胸口，不能只保留脸部。默认白底；需要透明时只修改分类规格，不修改工作流连线。

- [ ] **Step 4: 执行单选和多选测试**

在 `input/krea2_test_input.png` 上依次执行服装单选、发型单选、头像单选、服装+头像、发型+头像、服装+发型+头像。

Expected: 每次只有选中组执行；未选组无入库；选中组分别生成正确类型和分类的三件套。

- [ ] **Step 5: 检查分类比例**

为 `_验收_服装` 设置 16:9 覆盖配置，验证同一张服装图等比放入横向画布且没有拉伸；删除该覆盖后恢复 3:4。头像检查头肩构图，发型检查完整发区。

- [ ] **Step 6: 检查点**

若修改 `material.py`，重新运行 `tests-unit/goohai_image_library_test`；不提交。

---

### Task 8: 接入二次元 SAM3 路由

**Files:**
- Modify: `workflow/workflow_json/自建工作流/GHIL人物素材提取_写实与二次元.json`

**Interfaces:**
- Consumes: Task 5 的 `is_anime` 和人物 BBOX。
- Produces: 写实/二次元共用的服装、发型、头像输出接口，不改变入库节点参数。

- [ ] **Step 1: 添加二次元服装和发型分割**

服装默认使用 SAM3 文本提示 `clothing:4`，发型使用 `hair:1`，均结合当前人物 BBOX，阈值从 0.5 开始，细化次数 2。`:N` 是该模型文本解析器的最大实例数语法；连衣裙等专用分类可把服装提示改成 `dress:1` 或 `costume:1`，每次使用一个明确提示，不把多个类别当成一个短语。

每条路线与写实 mask 通过惰性 Switch 连接：`on_false=写实 mask`、`on_true=二次元 mask`、开关为 `is_anime`。不得让两条分割路线都为最终输出执行。

- [ ] **Step 2: 添加二次元头像定位**

优先使用 SAM3 `head/face` 定位，头发外轮廓使用二次元 hair mask。AnimeFace SemSeg 只在 SAM3 头像定位验收失败时作为对照路线启用，不与主路线同时执行。

头像仍调用同一个 `GoohaiMaterialNormalize` 和 `head_shoulders` 规则，不为二次元复制另一套入库逻辑。

- [ ] **Step 3: 验证自动和手动风格路由**

在 `input/fulilian_test.jpeg` 上分别测试自动、手动二次元、手动写实；在 `input/krea2_test_input.png` 上测试自动和手动写实。

Expected: 自动结果可预览；手动覆盖始终优先；每次只执行最终选中的分割路线。

- [ ] **Step 4: 执行二次元单选与多选验收**

依次执行服装、发型、头像、服装+发型+头像，以及四类全选。检查透明发丝、服装遮挡标记、头肩范围和 DWPose 骨架。SAM3 空结果必须显示原因并禁止该分支入库。

- [ ] **Step 5: 检查点**

保存最终节点布局、分组颜色和说明；不提交。

---

### Task 9: 接入默认关闭的 Qwen Image 2.1 补全

**Files:**
- Modify: `workflow/workflow_json/自建工作流/GHIL人物素材提取_写实与二次元.json`
- Modify: `custom_nodes/Goohai-ImageLibrary-Comfyui/README.md`

**Interfaces:**
- Consumes: 三条图像分支的裁剪图、目标遮罩、可选人工遮罩和用户 AI 开关。
- Produces: 惰性选择的纯提取/补全 IMAGE，以及仅在补全成功路径为 `True` 的 `ai_completed`。

- [ ] **Step 1: 建立共享模型加载和固定采样配方**

添加 Qwen Image 2.1 Turbo 的 UNET、CLIP、VAE 加载器。局部重绘使用一致性 LoRA 0.48，扩图使用扩图 LoRA 0.7，两者按任务互斥选择。

采样链固定为 `BasicGuider(cfg=1)`、`KSamplerSelect(euler)`、`RandomNoise`、`ManualSigmas` 和设计文档中的九步序列、`SamplerCustomAdvanced`、`VAEDecode`。高分辨率解码使用 tiled 版本。

- [ ] **Step 2: 建立局部补全和纯提取惰性旁路**

每条分支采用：

```text
裁剪图 + 缺失遮罩
  → GH_MaskCropV2
  → TextEncodeQwenImage21GH(填充)
  → SamplerCustomAdvanced
  → VAEDecode
  → GH_CropRestore
  → LazySwitchKJ.on_true

原始纯提取图 → LazySwitchKJ.on_false
用户 AI 开关 → LazySwitchKJ.switch
```

Switch 的两个输入都必须经 `/object_info` 或源码确认 `lazy=True`。DWPose 分支不连接该补全链。

- [ ] **Step 3: 连接 AI 标记和前后对比**

只有用户开启且实际走补全输出时，`ai_completed=True`。`Image Comparer (rgthree)` 的 A 为补全结果、B 为纯提取结果。补全发生执行错误时保留纯提取节点和预览；ComfyUI 明确报错后，用户关闭 AI 重新运行即可从纯提取路线入库，不自动吞掉模型异常。

- [ ] **Step 4: 验证关闭时零 AI 计算**

分别执行服装、发型、头像的 AI 关闭状态，保存 `executing` 记录。

Expected: 不出现 Qwen UNET/CLIP 加载、采样器、VAE 解码和 GH 局部补全节点；输出与纯提取路线一致，`AI补全` 字段不存在。

- [ ] **Step 5: 验证开启后的局部结果**

分别为服装、发型、头像选择一个边界裁切或明确遮罩案例，固定种子后运行。

Expected: 非补全区域无明显变化，补全区域没有严重身份漂移或发丝结构破坏；入库记录含 `AI补全: true`；缩略图来自最终补全图。

- [ ] **Step 6: 更新 README**

README 增加分类配置示例、两个辅助节点、入库新参数、默认 `待复核`、多选开关、DWPose 输出和 AI 默认关闭说明。保持现有目录和素材维护规则不变，不添加冗长实现日记。

- [ ] **Step 7: 检查点**

运行 GHIL 单元测试并检查 README 与实际节点参数一致；不提交。

---

### Task 10: 最终矩阵验收、文档同步和清理

**Files:**
- Modify: `workflow/workflow_json/自建工作流/GHIL人物素材提取_写实与二次元.json`
- Modify: `custom_nodes/Goohai-ImageLibrary-Comfyui/README.md`（仅修正验收发现的文档偏差）
- Modify: `workflow/workflow_json/自建工作流/构建方案/2026-11-28-GHIL人物素材提取工作流-design.md`（仅记录实施确认后的默认分类或接口澄清）

**Interfaces:**
- Consumes: 前九项任务的全部代码和工作流。
- Produces: 可交付的最终工作流、通过记录的测试结果及与实际行为一致的使用文档。

- [ ] **Step 1: 运行静态检查**

Run:

```bash
./venv/Scripts/python.exe -m pytest tests-unit/goohai_image_library_test -v
./venv/Scripts/python.exe "C:/Users/jacky/.kimi-code/skills/comfyui-workflow-craft/scripts/analyze_workflow.py" "workflow/workflow_json/自建工作流/GHIL人物素材提取_写实与二次元.json"
./venv/Scripts/python.exe -m py_compile custom_nodes/Goohai-ImageLibrary-Comfyui/material.py custom_nodes/Goohai-ImageLibrary-Comfyui/catalog.py custom_nodes/Goohai-ImageLibrary-Comfyui/__init__.py
```

检查所有模型路径、节点类型、连线、分组、默认开关、`widgets_values` 与 `widgets_values_named` 一致性。最终图只保留一个实际生效的 widget 数据源。

- [ ] **Step 2: 从最终交付 JSON 执行完整组合**

在 ComfyUI 中加载最终文件，通过“工作流 → 导出 API”得到该文件的 API prompt，再提交到本地 `/prompt`；不以另一个临时工作流代替。写实和二次元各执行：四个单选、服装+姿势、发型+头像、服装+发型+头像、四类全选。

Expected: 每次仅选中分支执行，输出类型、分类和元数据正确；未选分支没有写入。

- [ ] **Step 3: 执行边界和异常矩阵**

覆盖零人、多人、全身、半身、特写、复杂背景、低清晰度、遮挡和触边；测试已有分类、新分类、非法分类、重复标题、ID 冲突和损坏 JSON。

Expected: 零人/多人及质检失败不写文件；非法分类明确报错；重复 ID 自动后缀；损坏 JSON 不被覆盖；VLM 非法 JSON 有警告和回退。

- [ ] **Step 4: 检查磁盘三件套和图库可见性**

逐条核对本次验收 ID 的原图、缩略图和 JSON 路径。使用 Pillow 验证原图与缩略图宽高比一致，透明分类保留 Alpha。重新打开图库确认新记录可见，无需重启；插件更新后的浏览器使用 Ctrl+F5。

- [ ] **Step 5: 回归旧工作流**

加载并运行原 `GHIL写实素材提取套装.json` 的一条原有分支，确认新增可选输入未改变旧默认入库行为。测试输出使用验收分类，不写正式分类。

- [ ] **Step 6: 清理本次测试产物**

删除 `temp/ghil_multi_test.png` 及本次生成的临时 API prompt/执行日志。仅删除已确认由本次验收创建的 `_验收_*` 分类和待复核测试记录；若目录在验收前已存在，则只按本次 ID 删除记录和文件，不删除整个目录。

检查 ComfyUI 根目录、插件仓库和 workflow 仓库的 `git status`，报告所有变更，不触碰用户已有改动。

- [ ] **Step 7: 最终交付检查**

确认原工作流未修改、正式素材未污染、没有新增依赖、没有未授权下载、没有自动提交。向用户提供工作流路径、节点使用说明、模型清单、实际通过的测试及任何未通过的边界场景；未验证项目必须明确列出，不能宣称全部完成。
