# ComfyUI-FluxTrainer · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Extract Flux LoRA](#node-1) | `ExtractFluxLoRA` | 10 / 0 | `STRING` |
| [Flux Kohya Inference Sampler](#node-2) | `FluxKohyaInferenceSampler` | 11 / 0 | `IMAGE` |
| [Flux LoRA Train End](#node-3) | `FluxTrainEnd` | 2 / 0 | `STRING` |
| [Flux Train And Validate Loop](#node-4) | `FluxTrainAndValidateLoop` | 3 / 1 | `NETWORKTRAINER` · `INT` |
| [Flux Train Block Select](#node-5) | `FluxTrainBlockSelect` | 1 / 0 | `ARGS` |
| [Flux Train Loop](#node-6) | `FluxTrainLoop` | 2 / 0 | `NETWORKTRAINER` · `INT` |
| [Flux Train Resume](#node-7) | `FluxTrainResume` | 2 / 0 | `ARGS` |
| [Flux Train Save LoRA](#node-8) | `FluxTrainSave` | 3 / 0 | `NETWORKTRAINER` · `STRING` · `INT` |
| [Flux Train Save Model](#node-9) | `FluxTrainSaveModel` | 3 / 0 | `NETWORKTRAINER` · `STRING` · `INT` |
| [Flux Train Validate](#node-10) | `FluxTrainValidate` | 1 / 1 | `NETWORKTRAINER` · `IMAGE` |

<a name="node-1"></a>

### Extract Flux LoRA

工作流标识 `ExtractFluxLoRA`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Extract Flux LoRA"]
    A["clamp_quantile · FLOAT<br/>dim · INT<br/>finetuned_model · COMBO<br/>load_device · COMBO<br/>另有 6 项"] -->|必填| N
    N -->|输出| Z["output_path · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clamp_quantile` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `dim` | `INT` | 2 ～ 1024 |
| 必填 | `finetuned_model` | `COMBO` | 下拉选项 |
| 必填 | `load_device` | `COMBO` | 下拉选项 |
| 必填 | `mem_eff_safe_open` | `BOOLEAN` | 布尔值 |
| 必填 | `metadata` | `BOOLEAN` | 布尔值 |
| 必填 | `original_model` | `COMBO` | 下拉选项 |
| 必填 | `output_path` | `STRING` | 文本 |
| 必填 | `save_dtype` | `COMBO` | 下拉选项 |
| 必填 | `store_device` | `COMBO` | 下拉选项 |
| 输出 1 | `output_path` | `STRING` | 文本 |

<a name="node-2"></a>

### Flux Kohya Inference Sampler

工作流标识 `FluxKohyaInferenceSampler`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Flux Kohya Inference Sampler"]
    A["apply_t5_attn_mask · BOOLEAN<br/>flux_models · TRAIN_FLUX_MODELS<br/>guidance_scale · FLOAT<br/>height · INT<br/>另有 7 项"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `apply_t5_attn_mask` | `BOOLEAN` | 布尔值 |
| 必填 | `flux_models` | `TRAIN_FLUX_MODELS` | — |
| 必填 | `guidance_scale` | `FLOAT` | 1.0 ～ 32.0 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `lora_method` | `COMBO` | 下拉选项 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 256 |
| 必填 | `use_fp8` | `BOOLEAN` | 布尔值 |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### Flux LoRA Train End

工作流标识 `FluxTrainEnd`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Flux LoRA Train End"]
    A["network_trainer · NETWORKTRAINER<br/>save_state · BOOLEAN"] -->|必填| N
    N -->|输出| Z["lora_name · STRING<br/>metadata · STRING<br/>lora_path · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `network_trainer` | `NETWORKTRAINER` | — |
| 必填 | `save_state` | `BOOLEAN` | 布尔值 |
| 输出 1 | `lora_name` | `STRING` | 文本 |
| 输出 2 | `metadata` | `STRING` | 文本 |
| 输出 3 | `lora_path` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-4"></a>

### Flux Train And Validate Loop

工作流标识 `FluxTrainAndValidateLoop`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Flux Train And Validate Loop"]
    A["network_trainer · NETWORKTRAINER<br/>save_at_steps · INT<br/>validate_at_steps · INT"] -->|必填| N
    B["validation_settings · VALSETTINGS"] -->|可选| N
    N -->|输出| Z["network_trainer · NETWORKTRAINER<br/>steps · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `network_trainer` | `NETWORKTRAINER` | — |
| 必填 | `save_at_steps` | `INT` | 1 ～ 10000 |
| 必填 | `validate_at_steps` | `INT` | 1 ～ 10000 |
| 可选 | `validation_settings` | `VALSETTINGS` | — |
| 输出 1 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 2 | `steps` | `INT` | 整数 |

<a name="node-5"></a>

### Flux Train Block Select

工作流标识 `FluxTrainBlockSelect`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Flux Train Block Select"]
    A["include · STRING"] -->|必填| N
    N -->|输出| Z["block_args · ARGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `include` | `STRING` | 文本 |
| 输出 1 | `block_args` | `ARGS` | — |

<a name="node-6"></a>

### Flux Train Loop

工作流标识 `FluxTrainLoop`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Flux Train Loop"]
    A["network_trainer · NETWORKTRAINER<br/>steps · INT"] -->|必填| N
    N -->|输出| Z["network_trainer · NETWORKTRAINER<br/>steps · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `network_trainer` | `NETWORKTRAINER` | — |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 输出 1 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 2 | `steps` | `INT` | 整数 |

<a name="node-7"></a>

### Flux Train Resume

工作流标识 `FluxTrainResume`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Flux Train Resume"]
    A["load_state_path · STRING<br/>skip_until_initial_step · BOOLEAN"] -->|必填| N
    N -->|输出| Z["resume_args · ARGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `load_state_path` | `STRING` | 文本 |
| 必填 | `skip_until_initial_step` | `BOOLEAN` | 布尔值 |
| 输出 1 | `resume_args` | `ARGS` | — |

<a name="node-8"></a>

### Flux Train Save LoRA

工作流标识 `FluxTrainSave`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Flux Train Save LoRA"]
    A["copy_to_comfy_lora_folder · BOOLEAN<br/>network_trainer · NETWORKTRAINER<br/>save_state · BOOLEAN"] -->|必填| N
    N -->|输出| Z["network_trainer · NETWORKTRAINER<br/>lora_path · STRING<br/>steps · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `copy_to_comfy_lora_folder` | `BOOLEAN` | 布尔值 |
| 必填 | `network_trainer` | `NETWORKTRAINER` | — |
| 必填 | `save_state` | `BOOLEAN` | 布尔值 |
| 输出 1 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 2 | `lora_path` | `STRING` | 文本 |
| 输出 3 | `steps` | `INT` | 整数 |

<a name="node-9"></a>

### Flux Train Save Model

工作流标识 `FluxTrainSaveModel`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Flux Train Save Model"]
    A["copy_to_comfy_model_folder · BOOLEAN<br/>end_training · BOOLEAN<br/>network_trainer · NETWORKTRAINER"] -->|必填| N
    N -->|输出| Z["network_trainer · NETWORKTRAINER<br/>model_path · STRING<br/>steps · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `copy_to_comfy_model_folder` | `BOOLEAN` | 布尔值 |
| 必填 | `end_training` | `BOOLEAN` | 布尔值 |
| 必填 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 1 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 2 | `model_path` | `STRING` | 文本 |
| 输出 3 | `steps` | `INT` | 整数 |

<a name="node-10"></a>

### Flux Train Validate

工作流标识 `FluxTrainValidate`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Flux Train Validate"]
    A["network_trainer · NETWORKTRAINER"] -->|必填| N
    B["validation_settings · VALSETTINGS"] -->|可选| N
    N -->|输出| Z["network_trainer · NETWORKTRAINER<br/>validation_images · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `network_trainer` | `NETWORKTRAINER` | — |
| 可选 | `validation_settings` | `VALSETTINGS` | — |
| 输出 1 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 2 | `validation_images` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
