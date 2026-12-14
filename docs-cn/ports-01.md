# FluxTrainer · 接线图册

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

![Extract Flux LoRA · 接线图](art/node-001.svg)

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

![Flux Kohya Inference Sampler · 接线图](art/node-002.svg)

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

![Flux LoRA Train End · 接线图](art/node-003.svg)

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

![Flux Train And Validate Loop · 接线图](art/node-004.svg)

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

![Flux Train Block Select · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `include` | `STRING` | 文本 |
| 输出 1 | `block_args` | `ARGS` | — |

<a name="node-6"></a>

### Flux Train Loop

工作流标识 `FluxTrainLoop`　·　菜单 `FluxTrainer`

![Flux Train Loop · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `network_trainer` | `NETWORKTRAINER` | — |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 输出 1 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 2 | `steps` | `INT` | 整数 |

<a name="node-7"></a>

### Flux Train Resume

工作流标识 `FluxTrainResume`　·　菜单 `FluxTrainer`

![Flux Train Resume · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `load_state_path` | `STRING` | 文本 |
| 必填 | `skip_until_initial_step` | `BOOLEAN` | 布尔值 |
| 输出 1 | `resume_args` | `ARGS` | — |

<a name="node-8"></a>

### Flux Train Save LoRA

工作流标识 `FluxTrainSave`　·　菜单 `FluxTrainer`

![Flux Train Save LoRA · 接线图](art/node-008.svg)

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

![Flux Train Save Model · 接线图](art/node-009.svg)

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

![Flux Train Validate · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `network_trainer` | `NETWORKTRAINER` | — |
| 可选 | `validation_settings` | `VALSETTINGS` | — |
| 输出 1 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 2 | `validation_images` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
