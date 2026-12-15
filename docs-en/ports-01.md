# FluxTrainer · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `ExtractFluxLoRA` · Menu `FluxTrainer`

![Extract Flux LoRA · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clamp_quantile` | `FLOAT` | 0.0 to 1.0 |
| Required | `dim` | `INT` | 2 to 1024 |
| Required | `finetuned_model` | `COMBO` | Dropdown |
| Required | `load_device` | `COMBO` | Dropdown |
| Required | `mem_eff_safe_open` | `BOOLEAN` | Boolean |
| Required | `metadata` | `BOOLEAN` | Boolean |
| Required | `original_model` | `COMBO` | Dropdown |
| Required | `output_path` | `STRING` | Text |
| Required | `save_dtype` | `COMBO` | Dropdown |
| Required | `store_device` | `COMBO` | Dropdown |
| Output 1 | `output_path` | `STRING` | Text |

<a name="node-2"></a>

### Flux Kohya Inference Sampler

Workflow ID `FluxKohyaInferenceSampler` · Menu `FluxTrainer`

![Flux Kohya Inference Sampler · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `apply_t5_attn_mask` | `BOOLEAN` | Boolean |
| Required | `flux_models` | `TRAIN_FLUX_MODELS` | — |
| Required | `guidance_scale` | `FLOAT` | 1.0 to 32.0 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `lora_method` | `COMBO` | Dropdown |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `prompt` | `STRING` | Text |
| Required | `seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 256 |
| Required | `use_fp8` | `BOOLEAN` | Boolean |
| Required | `width` | `INT` | 64 to 4096 |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-3"></a>

### Flux LoRA Train End

Workflow ID `FluxTrainEnd` · Menu `FluxTrainer`

![Flux LoRA Train End · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `network_trainer` | `NETWORKTRAINER` | — |
| Required | `save_state` | `BOOLEAN` | Boolean |
| Output 1 | `lora_name` | `STRING` | Text |
| Output 2 | `metadata` | `STRING` | Text |
| Output 3 | `lora_path` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-4"></a>

### Flux Train And Validate Loop

Workflow ID `FluxTrainAndValidateLoop` · Menu `FluxTrainer`

![Flux Train And Validate Loop · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `network_trainer` | `NETWORKTRAINER` | — |
| Required | `save_at_steps` | `INT` | 1 to 10000 |
| Required | `validate_at_steps` | `INT` | 1 to 10000 |
| Optional | `validation_settings` | `VALSETTINGS` | — |
| Output 1 | `network_trainer` | `NETWORKTRAINER` | — |
| Output 2 | `steps` | `INT` | Integer |

<a name="node-5"></a>

### Flux Train Block Select

Workflow ID `FluxTrainBlockSelect` · Menu `FluxTrainer`

![Flux Train Block Select · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `include` | `STRING` | Text |
| Output 1 | `block_args` | `ARGS` | — |

<a name="node-6"></a>

### Flux Train Loop

Workflow ID `FluxTrainLoop` · Menu `FluxTrainer`

![Flux Train Loop · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `network_trainer` | `NETWORKTRAINER` | — |
| Required | `steps` | `INT` | 1 to 10000 |
| Output 1 | `network_trainer` | `NETWORKTRAINER` | — |
| Output 2 | `steps` | `INT` | Integer |

<a name="node-7"></a>

### Flux Train Resume

Workflow ID `FluxTrainResume` · Menu `FluxTrainer`

![Flux Train Resume · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `load_state_path` | `STRING` | Text |
| Required | `skip_until_initial_step` | `BOOLEAN` | Boolean |
| Output 1 | `resume_args` | `ARGS` | — |

<a name="node-8"></a>

### Flux Train Save LoRA

Workflow ID `FluxTrainSave` · Menu `FluxTrainer`

![Flux Train Save LoRA · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `copy_to_comfy_lora_folder` | `BOOLEAN` | Boolean |
| Required | `network_trainer` | `NETWORKTRAINER` | — |
| Required | `save_state` | `BOOLEAN` | Boolean |
| Output 1 | `network_trainer` | `NETWORKTRAINER` | — |
| Output 2 | `lora_path` | `STRING` | Text |
| Output 3 | `steps` | `INT` | Integer |

<a name="node-9"></a>

### Flux Train Save Model

Workflow ID `FluxTrainSaveModel` · Menu `FluxTrainer`

![Flux Train Save Model · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `copy_to_comfy_model_folder` | `BOOLEAN` | Boolean |
| Required | `end_training` | `BOOLEAN` | Boolean |
| Required | `network_trainer` | `NETWORKTRAINER` | — |
| Output 1 | `network_trainer` | `NETWORKTRAINER` | — |
| Output 2 | `model_path` | `STRING` | Text |
| Output 3 | `steps` | `INT` | Integer |

<a name="node-10"></a>

### Flux Train Validate

Workflow ID `FluxTrainValidate` · Menu `FluxTrainer`

![Flux Train Validate · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `network_trainer` | `NETWORKTRAINER` | — |
| Optional | `validation_settings` | `VALSETTINGS` | — |
| Output 1 | `network_trainer` | `NETWORKTRAINER` | — |
| Output 2 | `validation_images` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Next](ports-02.md)
