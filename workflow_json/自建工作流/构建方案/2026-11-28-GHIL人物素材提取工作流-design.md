# GHIL 人物素材提取工作流设计

日期：2026-11-28

基线：`custom_nodes/Goohai-ImageLibrary-Comfyui/workflow/GHIL写实素材提取套装.json`（只读参考，不覆盖）

计划产物：`workflow/workflow_json/自建工作流/GHIL人物素材提取_写实与二次元.json`

## 一、目标与已确认边界

从一张人物图片中提取用户选定的一种或多种素材：服装、发型、头像和姿势。输入可来自电商图片、人物摄影、电影写真及二次元图片。

已确认的产品决策：

- 四条提取分支可以任意单选或多选。
- 第一版只处理单人物图片；检测到零人或多人时停止入库，提示用户先裁剪或选择角色。
- 姿势产物是 DWPose 身体、手部和面部骨架图，不是人物去背图。
- 头像保留完整头部、颈部及肩部到胸口的适量区域，不是紧裁脸部。
- 画幅按分类配置；不同类型、不同分类允许有不同比例。
- 默认保留源图真实像素；允许用户显式开启 AI 补全，默认关闭。
- 分类由用户决定。可选择已有分类，也可通过现有入库节点先创建新分类再写入。
- 入库继续生成原图、缩略图和 JSON 元数据三件套，不另建平行素材格式。

第一版不包含自动逐人拆分、批量角色身份跟踪、换脸、身份重建、自动美颜和默认 AI 风格化。

## 二、基线工作流的问题

现有工作流有 32 个节点，四条分支分别重复执行人体解析、去背、VLM 反推和入库。主要限制是：

1. 使用说明要求只启用一条分支，不能清楚表达四类素材任意多选。
2. 四条分支各自调用 VLM，重复加载和推理，且没有共享风格判断。
3. 服装分割依赖偏写实的 Segformer/LIP，二次元图片缺少独立路线。
4. 姿势分支实际是全身人体去背，不是 DWPose 骨架。
5. 原图没有按分类进行统一的等比缩放、边距和画布治理。
6. 缺少人数、空遮罩、目标截断、有效分辨率和姿态关键点等入库前质量检查。
7. VLM 直接分析提取后的局部图，容易丢失原始人物和场景上下文。

## 三、总体架构

```text
人物图片
  ↓
输入治理：EXIF 纠正、保留原始像素、生成分析用小图
  ↓
单人预检：人数、人体完整度、人脸可见性、有效分辨率
  ↓
风格路由：自动 / 写实 / 二次元
  ↓
共享 VLM：一次生成风格判断及四类素材的结构化元数据
  ↓
 ┌────────┬────────┬────────┬────────┐
 服装分支  发型分支  头像分支  DWPose 分支
 语义分割  发丝分割  人脸定位  身体/手/脸关键点
 目标裁剪  完整发区  头肩裁剪  骨架渲染
 可选补全  可选补全  可选补全  不使用 AI 补全
 └────────┴────────┴────────┴────────┘
  ↓
按分类配置：等比缩放 → 锚点定位 → 补边 → 标准画幅
  ↓
质量检查 → 预览与复核 → 通过后才调用 Goohai 素材入库
```

原图始终只读，裁剪、去背和补全都作用于副本。分析小图只供检测和 VLM 使用，最终素材尽量从原始分辨率图像提取。

每个分支有独立的启用、分类、标题覆盖和关键词覆盖。禁用分支通过分组静音阻止计算及入库。AI 补全使用惰性旁路，关闭时不加载 Qwen Image 模型。

## 四、共享预检与风格路由

### 单人预检

使用 SAM3 Detect 的 `person` 文本提示，启用独立实例输出，获得人物遮罩和 BBOX。

- 零个有效人物：提示未检测到人物，不入库。
- 多于一个有效人物：提示先裁剪为单人，不自动选择最大人物。
- 恰好一个有效人物：记录人物边界、触边情况和有效面积，继续执行。
- 检测阈值初始值 0.5，遮罩细化次数初始值 2；后续根据写实和二次元验收集调整。

### 风格路由

提供 `自动 / 写实 / 二次元` 三态选择。自动模式由 VLM 判断风格，用户手动选择始终覆盖自动结果。风格只决定分割策略，不自动决定素材分类。

## 五、四类提取分支

### 服装

- 写实路线：`easy humanSegmentation` + Segformer B3 Clothes，按目标选择上装、连衣裙、裤裙、围巾等组件。
- 二次元路线：SAM3 Detect，在人物 BBOX 内使用可编辑的 `clothing / dress / costume` 等提示。
- 鞋、包和其他配饰默认不混入服装遮罩；分类配置可明确改变这一策略。
- 遮罩依次经过小碎块清理、填洞和边缘细化，再按服装边界扩展裁剪。
- 触碰画面边缘或存在遮挡时记录质量状态。纯提取模式保留真实结果并提示复核；AI 模式只处理明确指定的缺失区域。

### 发型

- 写实路线：LIP Human Parsing 的 hair 类别。
- 二次元路线：SAM3 Detect 的 `hair` 提示，并限制在当前人物区域。
- 默认提取完整发丝区域，不把脸部和服装混入遮罩。
- 长发、飘发和头饰分别记录质量状态；头饰是否保留由分类配置决定。
- VLM 根据原始人物图生成发色、长度、卷度、造型和风格，不根据透明发丝图猜测。

### 头像

- 写实路线：LIP 人脸区域或 MediaPipe FaceMesh 定位。
- 二次元路线：AnimeFace SemSeg 或 SAM3 `head/face` 辅助定位。
- 以人脸为锚点并合并头发外轮廓，向上保留完整头顶，向下扩展到肩部或胸口，水平兼顾双耳和发宽。
- 保留真实五官、颈部和适量肩部，不进行换脸、身份重建或自动美颜。
- 背景由分类配置决定为透明或纯色；必要时才使用 `GuHai_FaceAlignment` 做头像分支内的角度矫正。

### 姿势

- 使用 DWPreprocessor，启用身体、手部和面部关键点。
- 在原始人物图上检测，再根据人物范围规范化骨架画布。
- 输出标准 DWPose 黑底骨架图，不经过生成式补全。
- 保存视角及全身、半身、特写信息。缺少脚部不一律判失败，但必须明确标记。
- 手部或面部关键点不足时降低质量评分，不伪造关键点。

## 六、可选 AI 补全

AI 补全只用于服装、发型和头像，默认关闭，按分支单独控制。

- 仅交付用户明确遮罩引导的局部缺失重绘；自动边界延展已测试但未交付，不提供边界模式或通用场景扩图。
- 只处理裁剪块，不做整图 img2img；使用 `GH_MaskCropV2` 和 `GH_CropRestore` 保存并恢复局部上下文。
- 补全后再执行分类画幅规范化和质量检查。
- 保留纯提取结果及前后对比；补全失败时明确报错，用户关闭补全后可从纯提取路线入库，不自动吞掉模型异常。
- 补全素材写入 `AI补全: true`，不得与纯提取记录混淆。

Qwen Image 2.1 Turbo 使用固定九步 sigma：

```text
1.0, 0.978453, 0.954180, 0.926626, 0.895080, 0.845148, 0.704534, 0.414568, 0.150000, 0
```

`BasicGuider` 的 cfg 固定为 1，采样器固定 euler。局部补全使用局部一致性 LoRA 0.48，不使用通用场景扩图 LoRA。

## 七、分类规格与最终图像

分类配置保存到 `GHIL/my/category_profiles.json`，随素材库一起迁移和备份。配置由类型默认值与分类覆盖值组成：

```json
{
  "defaults": {
    "服装": {"width": 1152, "height": 1536, "background": "transparent", "margin": 0.06},
    "发型": {"width": 1152, "height": 1536, "background": "transparent", "margin": 0.08},
    "人像": {"width": 1152, "height": 1536, "background": "#FFFFFF", "margin": 0.05},
    "姿势": {"width": 1152, "height": 1536, "background": "#000000", "margin": 0.04}
  },
  "overrides": {
    "服装/汉服_三视图": {"width": 1536, "height": 864},
    "服装/结婚登记": {"width": 1536, "height": 768}
  }
}
```

规则：

1. 未配置的新分类继承所属类型默认值。
2. 使用 contain 等比缩放和补边，禁止拉伸，也不为凑比例裁掉目标内容。
3. 小图默认不强行放大，而是在标准画布中增加留白。
4. 服装和发型默认透明，头像默认白底，DWPose 默认黑底；分类可覆盖。
5. 最终图像交由现有入库节点保存为 PNG，透明分类保留 Alpha。
6. 缩略图继续由现有入库逻辑从最终原图生成，因此原图与缩略图比例一致。

## 八、元数据与入库契约

共享 VLM 对原始人物图执行一次结构化识别：

```json
{
  "style": "realistic | anime",
  "costume": {"title": "", "keywords": [], "english_keywords": ""},
  "hair": {"title": "", "keywords": [], "english_keywords": ""},
  "portrait": {"title": "", "keywords": [], "english_keywords": ""},
  "pose": {"title": "", "keywords": [], "english_keywords": "", "angle": "", "shot": ""}
}
```

- 用户填写的标题、关键词和分类优先于 VLM 结果。
- ID 继续由入库节点根据标题生成；标题为空时使用时间戳，冲突时追加 `_2`、`_3`。
- 姿势记录写入视角及全身/半身信息；视角未知时写“未知”，不把未知姿势一律写成“正面”。
- VLM 或 JSON 解析失败不阻止纯图像提取，回退到用户标题或时间戳；`Goohai 元数据状态` 在共享元数据区显示包含处理建议的中文警告，有效 JSON 不警告。
- 目标分类索引损坏时继续沿用现有入库节点的明确报错，不静默重建或覆盖。
- 最终记录必须满足现有 GHIL 规则：ID 为文件名去扩展名、类型内唯一，路径相对于类型根，JSON 记录与真实图片一一对应。

## 九、GHIL 辅助节点与现有节点扩展

### `GoohaiMaterialProfile`

职责：根据类型和分类读取规格配置，并提供必要的用户覆盖。

输入：类型、分类，以及可选的画布、背景、边距覆盖。

输出：规格对象和可读的配置摘要。规格对象只包含最终图像规范化需要的值，不携带模型或工作流状态。

### `GoohaiMaterialNormalize`

职责：对目标图执行可选的遮罩/BBOX 裁剪、等比缩放、锚点定位、补边和质量检查。

输入：图像、规格对象，以及可选遮罩、BBOX、锚点和是否允许放大。

输出：最终 IMAGE、质量报告和 passed 布尔值。质量报告至少包含源尺寸、输出尺寸、目标占比、触边、透明通道和失败原因。

### `GoohaiMetadataStatus`

职责：按 `parse_json_node` 相同的代码围栏容忍规则验证共享 VLM 原始 JSON，输出可见状态。非法 JSON 返回中文警告并提示检查原始输出或填写元数据覆盖，不阻断既有空值回退和图像提取；有效 JSON 不返回警告。

### `GoohaiImportMaterial` 扩展

增加四个有默认值的输入：

- `enabled=True`：为 False 时只返回空 ID 和既定 prompt，不写入文件，用于关闭分支或拦截质检失败素材。
- `angle=""`：姿势分支提供时写入实际视角；旧工作流未提供时保持原行为。
- `ai_completed=False`：为 True 时在记录中写入 `AI补全: true`。
- `shot=""`：姿势分支提供时写入 trim 后的实际景别；留空不新增字段。

用户分支开关仍由分组静音负责，确保禁用分支不执行。`enabled` 主要用于已经计算预览但质量检查未通过的情况。

## 十、模型清单

### 基础提取

- `models/checkpoints/sam3.1_multiplex_fp16.safetensors`：本机已有，用于人物检测和二次元分割。
- `models/segformer_b3_clothes/model.safetensors`：本机已有，写实服装分割。
- `models/onnx/parsing_lip.onnx`：本机已有，写实人体部位解析。
- `custom_nodes/comfyui_controlnet_aux/ckpts/yzd-v/DWPose/yolox_l.onnx`：本机已有，DWPose 人体检测。
- `custom_nodes/comfyui_controlnet_aux/ckpts/hr16/DWPose-TorchScript-BatchSize5/dw-ll_ucoco_384_bs5.torchscript.pt`：本机已有，DWPose 姿态估计。
- AnimeFace SemSeg 对应权重：节点已安装，实施时核查权重是否齐备。
- `models/LLM/Q35-4B-G-UD/Qwen3.5-4B-UD-Q8_K_XL.gguf` 及配套 mmproj：本机已有，默认 VLM。
- `models/LLM/Q38-27B-G-UD/Qwen3.8-27B-UD-Q5_K_XL.gguf` 及配套 mmproj：本机已有，可选高质量 VLM，不是必需项。

### 可选 AI 补全，本机已有

- `qwen_image2.1/qwen_image_2.1_turbo_bf16.safetensors`
- `qwen3vl_8b_bf16.safetensors`
- `qwen_image_2.1_vae_bf16.safetensors`
- `Qwen2.1 一致性无偏移_GH_V1.0.safetensors`

第一版不强制增加 RealESRGAN 或其他超分模型；小图优先保留真实像素并补边。

## 十一、节点清单

### 输入、检测与分割

- 核心：`LoadImage`、`CheckpointLoaderSimple`、`CLIPTextEncode`、`SAM3_Detect`
- Easy-Use：`easy humanSegmentation`
- controlnet_aux：`DWPreprocessor`、`AnimeFace_SemSegPreprocessor`
- Goohaitools：`RemoveBackgroundWithMask`、可选 `GuHai_FaceAlignment`

### 元数据

- `llama_cpp_model_loader`
- `llama_cpp_instruct_adv`
- `parse_json_node`
- 最终元数据预览节点

### 画幅与图像处理

- 新增 `GoohaiMaterialProfile`
- 新增 `GoohaiMaterialNormalize`
- `图像缩放范围孤海` / `图像缩放V2_孤海`
- AI 局部处理：`GH_MaskCropV2` + `GH_CropRestore`

### 可选 Qwen Image 2.1 补全

- `UNETLoader`、`CLIPLoader`、`VAELoader`
- `LoraLoaderModelOnly`
- `TextEncodeQwenImage21GH`
- `BasicGuider`、`KSamplerSelect`、`RandomNoise`
- `ManualSigmas`、`SamplerCustomAdvanced`
- `VAEDecode`；高分辨率时使用 tiled 版本

### 分支控制与界面

- `Fast Groups Muter (rgthree)`：独立启用四个提取组，禁用组中的预览和入库也不执行。
- `LazySwitchKJ`：AI 补全默认走纯提取旁路。
- `Label (rgthree)`、`Seed (rgthree)`、`Image Comparer (rgthree)`。
- 现有并扩展后的 `GoohaiImportMaterial`。

这些节点所属插件均已在本机安装，不需要新增第三方节点仓库。新增代码仅限于 GHIL 插件的辅助节点和入库扩展。

## 十二、异常处理

- 零人或多人：停止所有入库，给出单一、明确的预检提示。
- 空遮罩、目标占比异常或明显截断：对应分支显示待复核，不写正式分类。
- VLM 非法 JSON：回退标题和关键词，不掩盖警告，不阻断纯提取。
- AI 补全失败：保留纯提取节点和预览并明确报错；用户关闭补全后可从纯提取路线入库，不使用失败结果覆盖。
- 分类名非法：沿用现有分类校验，在执行前明确报错。
- 目标 JSON 损坏：停止该分类写入并保留原文件。
- 预期质量问题通过报告和 `enabled=False` 表达；模型缺失、依赖错误等真实异常应明确失败，不伪装成低质量素材。

## 十三、验收矩阵

1. 写实和二次元分别执行服装、发型、头像、姿势单选，以及双选、三选和全选。
2. 输入覆盖全身、半身、特写、复杂背景、低清晰度、遮挡和画面边缘截断。
3. 零人和多人输入均不产生素材文件。
4. 通过 WebSocket `executing` 记录确认禁用分支未执行；关闭 AI 时不执行 Qwen 加载和采样节点。
5. 分别测试已有分类、新分类、非法分类、重复标题和 ID 冲突。
6. 检查每个分类的最终画幅、透明通道、边距以及原图与缩略图比例。
7. 检查 JSON、原图和缩略图路径一一对应，重新打开图库即可看到记录。
8. DWPose 分别验收全身、半身和手部关键点；半身素材不得因缺少脚部被误判为失败。
9. AI 补全检查前后差异、非补全区域保真和 `AI补全` 标记。
10. 回归旧工作流，确认入库节点新增输入的默认行为不变。
11. 从最终交付 JSON 转换 API prompt，真实执行默认主链路、每个可选分支和 AI 开启路径。
12. 查看实际输出图片、尺寸、元数据和执行历史，确认无空图、异常拉伸和明显分块缝。

## 十四、交付约束

- 原工作流和现有 GHIL 素材不覆盖、不迁移。
- 新工作流写入计划产物路径，不放入插件官方 workflow 目录。
- 实施前先核查 SAM3、DWPose 和 AnimeFace 权重；模型下载必须由用户明确授权。
- 实施完成后才进行真实图片验收；静态连线和导入成功不能代替运行验收。
