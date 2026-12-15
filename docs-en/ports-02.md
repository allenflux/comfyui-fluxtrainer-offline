# FluxTrainer · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Flux Train Validation Settings](#node-11) | `FluxTrainValidationSettings` | 8 / 0 | `VALSETTINGS` |
| [Flux Trainer Loss Config](#node-12) | `FluxTrainerLossConfig` | 4 / 0 | `ARGS` |
| [FluxTrain ModelSelect](#node-13) | `FluxTrainModelSelect` | 4 / 1 | `TRAIN_FLUX_MODELS` |
| [Init Flux LoRA Training](#node-14) | `InitFluxLoRATraining` | 28 / 9 | `NETWORKTRAINER` · `INT` · `KOHYA_ARGS` |
| [Init Flux Training](#node-15) | `InitFluxTraining` | 30 / 2 | `NETWORKTRAINER` · `INT` · `KOHYA_ARGS` |
| [Optimizer Config](#node-16) | `OptimizerConfig` | 8 / 0 | `ARGS` |
| [Optimizer Config Adafactor](#node-17) | `OptimizerConfigAdafactor` | 11 / 0 | `ARGS` |
| [Optimizer Config Prodigy](#node-18) | `OptimizerConfigProdigy` | 10 / 0 | `ARGS` |
| [Optimizer Config ProdigyPlusScheduleFree](#node-19) | `OptimizerConfigProdigyPlusScheduleFree` | 16 / 0 | `ARGS` |
| [SD3 Train Validation Settings](#node-20) | `SD3TrainValidationSettings` | 5 / 0 | `VALSETTINGS` |

<a name="node-11"></a>

### Flux Train Validation Settings

Workflow ID `FluxTrainValidationSettings` · Menu `FluxTrainer`

![Flux Train Validation Settings · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base_shift` | `FLOAT` | 0.0 to 10.0 |
| Required | `guidance_scale` | `FLOAT` | 1.0 to 32.0 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `max_shift` | `FLOAT` | 0.0 to 10.0 |
| Required | `seed` | `INT` | Integer |
| Required | `shift` | `BOOLEAN` | Boolean |
| Required | `steps` | `INT` | 1 to 256 |
| Required | `width` | `INT` | 64 to 4096 |
| Output 1 | `validation_settings` | `VALSETTINGS` | — |

<a name="node-12"></a>

### Flux Trainer Loss Config

Workflow ID `FluxTrainerLossConfig` · Menu `FluxTrainer`

![Flux Trainer Loss Config · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `huber_c` | `FLOAT` | Float |
| Required | `huber_scale` | `FLOAT` | Float |
| Required | `huber_schedule` | `COMBO` | Dropdown |
| Required | `loss_type` | `COMBO` | Dropdown |
| Output 1 | `loss_args` | `ARGS` | — |

<a name="node-13"></a>

### FluxTrain ModelSelect

Workflow ID `FluxTrainModelSelect` · Menu `FluxTrainer`

![FluxTrain ModelSelect · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_l` | `COMBO` | Dropdown |
| Required | `t5` | `COMBO` | Dropdown |
| Required | `transformer` | `COMBO` | Dropdown |
| Required | `vae` | `COMBO` | Dropdown |
| Optional | `lora_path` | `STRING` | Connected input |
| Output 1 | `flux_models` | `TRAIN_FLUX_MODELS` | — |

<a name="node-14"></a>

### Init Flux LoRA Training

Workflow ID `InitFluxLoRATraining` · Menu `FluxTrainer`

![Init Flux LoRA Training · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `apply_t5_attn_mask` | `BOOLEAN` | Boolean |
| Required | `attention_mode` | `COMBO` | Dropdown |
| Required | `blocks_to_swap` | `INT` | Integer |
| Required | `cache_latents` | `COMBO` | Dropdown |
| Required | `cache_text_encoder_outputs` | `COMBO` | Dropdown |
| Required | `dataset` | `JSON` | — |
| Required | `discrete_flow_shift` | `FLOAT` | 0.0 to 10.0 |
| Required | `flux_models` | `TRAIN_FLUX_MODELS` | — |
| Required | `fp8_base` | `BOOLEAN` | Boolean |
| Required | `gradient_dtype` | `COMBO` | Dropdown |
| Required | `guidance_scale` | `FLOAT` | 1.0 to 32.0 |
| Required | `highvram` | `BOOLEAN` | Boolean |
| Required | `learning_rate` | `FLOAT` | 0.0 to 10.0 |
| Required | `logit_mean` | `FLOAT` | 0.0 to 1.0 |
| Required | `logit_std` | `FLOAT` | 0.0 to 1.0 |
| Required | `max_train_steps` | `INT` | 1 to 100000 |
| Required | `mode_scale` | `FLOAT` | 0.0 to 10.0 |
| Required | `model_prediction_type` | `COMBO` | Dropdown |
| Required | `network_alpha` | `FLOAT` | 0.0 to 2048.0 |
| Required | `network_dim` | `INT` | 1 to 100000 |
| Required | `optimizer_settings` | `ARGS` | — |
| Required | `output_dir` | `STRING` | Text |
| Required | `output_name` | `STRING` | Text |
| Required | `sample_prompts` | `STRING` | Text |
| Required | `save_dtype` | `COMBO` | Dropdown |
| Required | `sigmoid_scale` | `FLOAT` | 0.0 to 10.0 |
| Required | `timestep_sampling` | `COMBO` | Dropdown |
| Required | `weighting_scheme` | `COMBO` | Dropdown |
| Optional | `T5_lr` | `FLOAT` | 0.0 to 10.0 |
| Optional | `additional_args` | `STRING` | Text |
| Optional | `block_args` | `ARGS` | — |
| Optional | `clip_l_lr` | `FLOAT` | 0.0 to 10.0 |
| Optional | `gradient_checkpointing` | `COMBO` | Dropdown |
| Optional | `loss_args` | `ARGS` | — |
| Optional | `network_config` | `NETWORK_CONFIG` | — |
| Optional | `resume_args` | `ARGS` | — |
| Optional | `train_text_encoder` | `COMBO` | Dropdown |
| Output 1 | `network_trainer` | `NETWORKTRAINER` | — |
| Output 2 | `epochs_count` | `INT` | Integer |
| Output 3 | `args` | `KOHYA_ARGS` | — |

<a name="node-15"></a>

### Init Flux Training

Workflow ID `InitFluxTraining` · Menu `FluxTrainer`

![Init Flux Training · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `apply_t5_attn_mask` | `BOOLEAN` | Boolean |
| Required | `attention_mode` | `COMBO` | Dropdown |
| Required | `blocks_to_swap` | `INT` | 0 to 100 |
| Required | `cache_latents` | `COMBO` | Dropdown |
| Required | `cache_text_encoder_outputs` | `COMBO` | Dropdown |
| Required | `cpu_offload_checkpointing` | `BOOLEAN` | Boolean |
| Required | `dataset` | `JSON` | — |
| Required | `discrete_flow_shift` | `FLOAT` | 0.0 to 10.0 |
| Required | `flux_models` | `TRAIN_FLUX_MODELS` | — |
| Required | `fp8_base` | `BOOLEAN` | Boolean |
| Required | `gradient_dtype` | `COMBO` | Dropdown |
| Required | `guidance_scale` | `FLOAT` | 1.0 to 32.0 |
| Required | `highvram` | `BOOLEAN` | Boolean |
| Required | `learning_rate` | `FLOAT` | 0.0 to 10.0 |
| Required | `logit_mean` | `FLOAT` | 0.0 to 1.0 |
| Required | `logit_std` | `FLOAT` | 0.0 to 1.0 |
| Required | `loss_type` | `COMBO` | Dropdown |
| Required | `max_train_steps` | `INT` | 1 to 100000 |
| Required | `mode_scale` | `FLOAT` | 0.0 to 10.0 |
| Required | `model_prediction_type` | `COMBO` | Dropdown |
| Required | `optimizer_fusing` | `COMBO` | Dropdown |
| Required | `optimizer_settings` | `ARGS` | — |
| Required | `output_dir` | `STRING` | Text |
| Required | `output_name` | `STRING` | Text |
| Required | `sample_prompts` | `STRING` | Text |
| Required | `save_dtype` | `COMBO` | Dropdown |
| Required | `sigmoid_scale` | `FLOAT` | 0.0 to 10.0 |
| Required | `t5xxl_max_token_length` | `INT` | 64 to 4096 |
| Required | `timestep_sampling` | `COMBO` | Dropdown |
| Required | `weighting_scheme` | `COMBO` | Dropdown |
| Optional | `additional_args` | `STRING` | Text |
| Optional | `resume_args` | `ARGS` | — |
| Output 1 | `network_trainer` | `NETWORKTRAINER` | — |
| Output 2 | `epochs_count` | `INT` | Integer |
| Output 3 | `args` | `KOHYA_ARGS` | — |

<a name="node-16"></a>

### Optimizer Config

Workflow ID `OptimizerConfig` · Menu `FluxTrainer`

![Optimizer Config · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `extra_optimizer_args` | `STRING` | Text |
| Required | `lr_scheduler` | `COMBO` | Dropdown |
| Required | `lr_scheduler_num_cycles` | `INT` | Integer |
| Required | `lr_scheduler_power` | `FLOAT` | Float |
| Required | `lr_warmup_steps` | `INT` | Integer |
| Required | `max_grad_norm` | `FLOAT` | Float |
| Required | `min_snr_gamma` | `FLOAT` | Float |
| Required | `optimizer_type` | `COMBO` | Dropdown |
| Output 1 | `optimizer_settings` | `ARGS` | — |

<a name="node-17"></a>

### Optimizer Config Adafactor

Workflow ID `OptimizerConfigAdafactor` · Menu `FluxTrainer`

![Optimizer Config Adafactor · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_threshold` | `FLOAT` | Float |
| Required | `extra_optimizer_args` | `STRING` | Text |
| Required | `lr_scheduler` | `COMBO` | Dropdown |
| Required | `lr_scheduler_num_cycles` | `INT` | Integer |
| Required | `lr_scheduler_power` | `FLOAT` | Float |
| Required | `lr_warmup_steps` | `INT` | Integer |
| Required | `max_grad_norm` | `FLOAT` | Float |
| Required | `min_snr_gamma` | `FLOAT` | Float |
| Required | `relative_step` | `BOOLEAN` | Boolean |
| Required | `scale_parameter` | `BOOLEAN` | Boolean |
| Required | `warmup_init` | `BOOLEAN` | Boolean |
| Output 1 | `optimizer_settings` | `ARGS` | — |

<a name="node-18"></a>

### Optimizer Config Prodigy

Workflow ID `OptimizerConfigProdigy` · Menu `FluxTrainer`

![Optimizer Config Prodigy · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `decouple` | `BOOLEAN` | Boolean |
| Required | `extra_optimizer_args` | `STRING` | Text |
| Required | `lr_scheduler` | `COMBO` | Dropdown |
| Required | `lr_scheduler_num_cycles` | `INT` | Integer |
| Required | `lr_scheduler_power` | `FLOAT` | Float |
| Required | `lr_warmup_steps` | `INT` | Integer |
| Required | `max_grad_norm` | `FLOAT` | Float |
| Required | `min_snr_gamma` | `FLOAT` | Float |
| Required | `use_bias_correction` | `BOOLEAN` | Boolean |
| Required | `weight_decay` | `FLOAT` | Float |
| Output 1 | `optimizer_settings` | `ARGS` | — |

<a name="node-19"></a>

### Optimizer Config ProdigyPlusScheduleFree

Workflow ID `OptimizerConfigProdigyPlusScheduleFree` · Menu `FluxTrainer`

![Optimizer Config ProdigyPlusScheduleFree · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `d0` | `FLOAT` | Float |
| Required | `d_coef` | `FLOAT` | Float |
| Required | `extra_optimizer_args` | `STRING` | Text |
| Required | `lr` | `FLOAT` | Float |
| Required | `max_grad_norm` | `FLOAT` | Float |
| Required | `min_snr_gamma` | `FLOAT` | Float |
| Required | `prodigy_steps` | `INT` | Integer |
| Required | `split_groups` | `BOOLEAN` | Boolean |
| Required | `stochastic_rounding` | `BOOLEAN` | Boolean |
| Required | `use_adopt` | `BOOLEAN` | Boolean |
| Required | `use_bias_correction` | `BOOLEAN` | Boolean |
| Required | `use_cautious` | `BOOLEAN` | Boolean |
| Required | `use_focus ` (includes one trailing space) | `BOOLEAN` | Boolean |
| Required | `use_grams` | `BOOLEAN` | Boolean |
| Required | `use_orthograd` | `BOOLEAN` | Boolean |
| Required | `use_stableadamw` | `BOOLEAN` | Boolean |
| Output 1 | `optimizer_settings` | `ARGS` | — |

<a name="node-20"></a>

### SD3 Train Validation Settings

Workflow ID `SD3TrainValidationSettings` · Menu `FluxTrainer`

![SD3 Train Validation Settings · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `guidance_scale` | `FLOAT` | 1.0 to 32.0 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 256 |
| Required | `width` | `INT` | 64 to 4096 |
| Output 1 | `validation_settings` | `VALSETTINGS` | — |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
