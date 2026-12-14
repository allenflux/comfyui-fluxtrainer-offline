# ComfyUI-FluxTrainer · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Train Dataset Regularization](#node-21) | `TrainDatasetRegularization` | 3 / 0 | `JSON` |
| [Train Network Config](#node-22) | `TrainNetworkConfig` | 4 / 0 | `NETWORK_CONFIG` |
| [TrainDatasetAdd](#node-23) | `TrainDatasetAdd` | 11 / 1 | `JSON` |
| [TrainDatasetGeneralConfig](#node-24) | `TrainDatasetGeneralConfig` | 5 / 2 | `JSON` |
| [Upload To HuggingFace](#node-25) | `UploadToHuggingFace` | 5 / 1 | `NETWORKTRAINER` · `STRING` |
| [Visualize Loss](#node-26) | `VisualizeLoss` | 7 / 0 | `IMAGE` · `FLOAT` |
| [Init SD3 LoRA Training](#node-27) | `InitSD3LoRATraining` | 24 / 4 | `NETWORKTRAINER` · `INT` · `KOHYA_ARGS` |
| [SD3 Model Select](#node-28) | `SD3ModelSelect` | 4 / 1 | `TRAIN_SD3_MODELS` |
| [Init SDXL LoRA Training](#node-29) | `InitSDXLLoRATraining` | 23 / 5 | `NETWORKTRAINER` · `INT` · `KOHYA_ARGS` |
| [SDXL Model Select](#node-30) | `SDXLModelSelect` | 1 / 1 | `TRAIN_SDXL_MODELS` |

<a name="node-21"></a>

### Train Dataset Regularization

工作流标识 `TrainDatasetRegularization`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Train Dataset Regularization"]
    A["class_tokens · STRING<br/>dataset_path · STRING<br/>num_repeats · INT"] -->|必填| N
    N -->|输出| Z["subset · JSON"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `class_tokens` | `STRING` | 文本 |
| 必填 | `dataset_path` | `STRING` | 文本 |
| 必填 | `num_repeats` | `INT` | 整数 |
| 输出 1 | `subset` | `JSON` | — |

<a name="node-22"></a>

### Train Network Config

工作流标识 `TrainNetworkConfig`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Train Network Config"]
    A["extra_network_args · STRING<br/>factor · INT<br/>lycoris_preset · COMBO<br/>network_type · COMBO"] -->|必填| N
    N -->|输出| Z["network_config · NETWORK_CONFIG"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `extra_network_args` | `STRING` | 文本 |
| 必填 | `factor` | `INT` | -1 ～ 16 |
| 必填 | `lycoris_preset` | `COMBO` | 下拉选项 |
| 必填 | `network_type` | `COMBO` | 下拉选项 |
| 输出 1 | `network_config` | `NETWORK_CONFIG` | — |

<a name="node-23"></a>

### TrainDatasetAdd

工作流标识 `TrainDatasetAdd`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["TrainDatasetAdd"]
    A["batch_size · INT<br/>bucket_no_upscale · BOOLEAN<br/>class_tokens · STRING<br/>dataset_config · JSON<br/>另有 7 项"] -->|必填| N
    B["regularization · JSON"] -->|可选| N
    N -->|输出| Z["dataset · JSON"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `batch_size` | `INT` | 整数 |
| 必填 | `bucket_no_upscale` | `BOOLEAN` | 布尔值 |
| 必填 | `class_tokens` | `STRING` | 文本 |
| 必填 | `dataset_config` | `JSON` | — |
| 必填 | `dataset_path` | `STRING` | 文本 |
| 必填 | `enable_bucket` | `BOOLEAN` | 布尔值 |
| 必填 | `height` | `INT` | 整数 |
| 必填 | `max_bucket_reso` | `INT` | 64 ～ 4096 |
| 必填 | `min_bucket_reso` | `INT` | 64 ～ 4096 |
| 必填 | `num_repeats` | `INT` | 整数 |
| 必填 | `width` | `INT` | 整数 |
| 可选 | `regularization` | `JSON` | — |
| 输出 1 | `dataset` | `JSON` | — |

<a name="node-24"></a>

### TrainDatasetGeneralConfig

工作流标识 `TrainDatasetGeneralConfig`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["TrainDatasetGeneralConfig"]
    A["alpha_mask · BOOLEAN<br/>caption_dropout_rate · FLOAT<br/>color_aug · BOOLEAN<br/>flip_aug · BOOLEAN<br/>另有 1 项"] -->|必填| N
    B["caption_extension · STRING<br/>reset_on_queue · BOOLEAN"] -->|可选| N
    N -->|输出| Z["dataset_general · JSON"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `alpha_mask` | `BOOLEAN` | 布尔值 |
| 必填 | `caption_dropout_rate` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `color_aug` | `BOOLEAN` | 布尔值 |
| 必填 | `flip_aug` | `BOOLEAN` | 布尔值 |
| 必填 | `shuffle_caption` | `BOOLEAN` | 布尔值 |
| 可选 | `caption_extension` | `STRING` | 文本 |
| 可选 | `reset_on_queue` | `BOOLEAN` | 布尔值 |
| 输出 1 | `dataset_general` | `JSON` | — |

<a name="node-25"></a>

### Upload To HuggingFace

工作流标识 `UploadToHuggingFace`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Upload To HuggingFace"]
    A["network_trainer · NETWORKTRAINER<br/>private · BOOLEAN<br/>repo_id · STRING<br/>revision · STRING<br/>另有 1 项"] -->|必填| N
    B["token · STRING"] -->|可选| N
    N -->|输出| Z["network_trainer · NETWORKTRAINER<br/>status · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `network_trainer` | `NETWORKTRAINER` | — |
| 必填 | `private` | `BOOLEAN` | 布尔值 |
| 必填 | `repo_id` | `STRING` | 文本 |
| 必填 | `revision` | `STRING` | 文本 |
| 必填 | `source_path` | `STRING` | 文本 |
| 可选 | `token` | `STRING` | 文本 |
| 输出 1 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 2 | `status` | `STRING` | 文本 |

<a name="node-26"></a>

### Visualize Loss

工作流标识 `VisualizeLoss`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Visualize Loss"]
    A["height · INT<br/>log_scale · BOOLEAN<br/>network_trainer · NETWORKTRAINER<br/>normalize_y · BOOLEAN<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["plot · IMAGE<br/>loss_list · FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `height` | `INT` | 256 ～ 4096 |
| 必填 | `log_scale` | `BOOLEAN` | 布尔值 |
| 必填 | `network_trainer` | `NETWORKTRAINER` | — |
| 必填 | `normalize_y` | `BOOLEAN` | 布尔值 |
| 必填 | `plot_style` | `COMBO` | 下拉选项 |
| 必填 | `width` | `INT` | 256 ～ 4096 |
| 必填 | `window_size` | `INT` | 0 ～ 10000 |
| 输出 1 | `plot` | `IMAGE` | 图像批次 |
| 输出 2 | `loss_list` | `FLOAT` | 浮点数 |

<a name="node-27"></a>

### Init SD3 LoRA Training

工作流标识 `InitSD3LoRATraining`　·　菜单 `FluxTrainer/SD3`

```mermaid
flowchart LR
    N["Init SD3 LoRA Training"]
    A["T5_lr · FLOAT<br/>attention_mode · COMBO<br/>blocks_to_swap · INT<br/>cache_latents · COMBO<br/>另有 20 项"] -->|必填| N
    B["additional_args · STRING<br/>block_args · ARGS<br/>loss_args · ARGS<br/>resume_args · ARGS"] -->|可选| N
    N -->|输出| Z["network_trainer · NETWORKTRAINER<br/>epochs_count · INT<br/>args · KOHYA_ARGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `T5_lr` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `attention_mode` | `COMBO` | 下拉选项 |
| 必填 | `blocks_to_swap` | `INT` | 0 ～ 100 |
| 必填 | `cache_latents` | `COMBO` | 下拉选项 |
| 必填 | `cache_text_encoder_outputs` | `COMBO` | 下拉选项 |
| 必填 | `clip_g_lr` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `clip_l_lr` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `dataset` | `JSON` | — |
| 必填 | `fp8_base` | `BOOLEAN` | 布尔值 |
| 必填 | `gradient_checkpointing` | `COMBO` | 下拉选项 |
| 必填 | `gradient_dtype` | `COMBO` | 下拉选项 |
| 必填 | `highvram` | `BOOLEAN` | 布尔值 |
| 必填 | `learning_rate` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `max_train_steps` | `INT` | 1 ～ 100000 |
| 必填 | `network_alpha` | `FLOAT` | 0.0 ～ 2048.0 |
| 必填 | `network_dim` | `INT` | 1 ～ 2048 |
| 必填 | `optimizer_settings` | `ARGS` | — |
| 必填 | `output_dir` | `STRING` | 文本 |
| 必填 | `output_name` | `STRING` | 文本 |
| 必填 | `sample_prompts` | `STRING` | 文本 |
| 必填 | `save_dtype` | `COMBO` | 下拉选项 |
| 必填 | `sd3_models` | `TRAIN_SD3_MODELS` | — |
| 必填 | `train_text_encoder` | `COMBO` | 下拉选项 |
| 必填 | `training_shift `（末尾含一个空格） | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `additional_args` | `STRING` | 文本 |
| 可选 | `block_args` | `ARGS` | — |
| 可选 | `loss_args` | `ARGS` | — |
| 可选 | `resume_args` | `ARGS` | — |
| 输出 1 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 2 | `epochs_count` | `INT` | 整数 |
| 输出 3 | `args` | `KOHYA_ARGS` | — |

<a name="node-28"></a>

### SD3 Model Select

工作流标识 `SD3ModelSelect`　·　菜单 `FluxTrainer/SD3`

```mermaid
flowchart LR
    N["SD3 Model Select"]
    A["clip_g · COMBO<br/>clip_l · COMBO<br/>t5 · COMBO<br/>transformer · COMBO"] -->|必填| N
    B["lora_path · STRING"] -->|可选| N
    N -->|输出| Z["sd3_models · TRAIN_SD3_MODELS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_g` | `COMBO` | 下拉选项 |
| 必填 | `clip_l` | `COMBO` | 下拉选项 |
| 必填 | `t5` | `COMBO` | 下拉选项 |
| 必填 | `transformer` | `COMBO` | 下拉选项 |
| 可选 | `lora_path` | `STRING` | 接线输入 |
| 输出 1 | `sd3_models` | `TRAIN_SD3_MODELS` | — |

<a name="node-29"></a>

### Init SDXL LoRA Training

工作流标识 `InitSDXLLoRATraining`　·　菜单 `FluxTrainer/SDXL`

```mermaid
flowchart LR
    N["Init SDXL LoRA Training"]
    A["SDXL_models · TRAIN_SDXL_MODELS<br/>attention_mode · COMBO<br/>blocks_to_swap · INT<br/>cache_latents · COMBO<br/>另有 19 项"] -->|必填| N
    B["additional_args · STRING<br/>block_args · ARGS<br/>loss_args · ARGS<br/>network_config · NETWORK_CONFIG<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["network_trainer · NETWORKTRAINER<br/>epochs_count · INT<br/>args · KOHYA_ARGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `SDXL_models` | `TRAIN_SDXL_MODELS` | — |
| 必填 | `attention_mode` | `COMBO` | 下拉选项 |
| 必填 | `blocks_to_swap` | `INT` | 0 ～ 100 |
| 必填 | `cache_latents` | `COMBO` | 下拉选项 |
| 必填 | `cache_text_encoder_outputs` | `COMBO` | 下拉选项 |
| 必填 | `clip_g_lr` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `clip_l_lr` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `dataset` | `JSON` | — |
| 必填 | `fp8_base` | `BOOLEAN` | 布尔值 |
| 必填 | `gradient_checkpointing` | `COMBO` | 下拉选项 |
| 必填 | `gradient_dtype` | `COMBO` | 下拉选项 |
| 必填 | `highvram` | `BOOLEAN` | 布尔值 |
| 必填 | `learning_rate` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `max_train_steps` | `INT` | 1 ～ 100000 |
| 必填 | `network_alpha` | `FLOAT` | 0.0 ～ 2048.0 |
| 必填 | `network_dim` | `INT` | 1 ～ 100000 |
| 必填 | `optimizer_settings` | `ARGS` | — |
| 必填 | `output_dir` | `STRING` | 文本 |
| 必填 | `output_name` | `STRING` | 文本 |
| 必填 | `sample_prompts_neg` | `STRING` | 文本 |
| 必填 | `sample_prompts_pos` | `STRING` | 文本 |
| 必填 | `save_dtype` | `COMBO` | 下拉选项 |
| 必填 | `train_text_encoder` | `COMBO` | 下拉选项 |
| 可选 | `additional_args` | `STRING` | 文本 |
| 可选 | `block_args` | `ARGS` | — |
| 可选 | `loss_args` | `ARGS` | — |
| 可选 | `network_config` | `NETWORK_CONFIG` | — |
| 可选 | `resume_args` | `ARGS` | — |
| 输出 1 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 2 | `epochs_count` | `INT` | 整数 |
| 输出 3 | `args` | `KOHYA_ARGS` | — |

<a name="node-30"></a>

### SDXL Model Select

工作流标识 `SDXLModelSelect`　·　菜单 `FluxTrainer/SDXL`

```mermaid
flowchart LR
    N["SDXL Model Select"]
    A["checkpoint · COMBO"] -->|必填| N
    B["lora_path · STRING"] -->|可选| N
    N -->|输出| Z["sdxl_models · TRAIN_SDXL_MODELS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `checkpoint` | `COMBO` | 下拉选项 |
| 可选 | `lora_path` | `STRING` | 接线输入 |
| 输出 1 | `sdxl_models` | `TRAIN_SDXL_MODELS` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
