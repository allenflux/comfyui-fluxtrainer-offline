# ComfyUI-FluxTrainer · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `FluxTrainValidationSettings`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Flux Train Validation Settings"]
    A["base_shift · FLOAT<br/>guidance_scale · FLOAT<br/>height · INT<br/>max_shift · FLOAT<br/>另有 4 项"] -->|必填| N
    N -->|输出| Z["validation_settings · VALSETTINGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_shift` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `guidance_scale` | `FLOAT` | 1.0 ～ 32.0 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `max_shift` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `shift` | `BOOLEAN` | 布尔值 |
| 必填 | `steps` | `INT` | 1 ～ 256 |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 输出 1 | `validation_settings` | `VALSETTINGS` | — |

<a name="node-12"></a>

### Flux Trainer Loss Config

工作流标识 `FluxTrainerLossConfig`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Flux Trainer Loss Config"]
    A["huber_c · FLOAT<br/>huber_scale · FLOAT<br/>huber_schedule · COMBO<br/>loss_type · COMBO"] -->|必填| N
    N -->|输出| Z["loss_args · ARGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `huber_c` | `FLOAT` | 浮点数 |
| 必填 | `huber_scale` | `FLOAT` | 浮点数 |
| 必填 | `huber_schedule` | `COMBO` | 下拉选项 |
| 必填 | `loss_type` | `COMBO` | 下拉选项 |
| 输出 1 | `loss_args` | `ARGS` | — |

<a name="node-13"></a>

### FluxTrain ModelSelect

工作流标识 `FluxTrainModelSelect`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["FluxTrain ModelSelect"]
    A["clip_l · COMBO<br/>t5 · COMBO<br/>transformer · COMBO<br/>vae · COMBO"] -->|必填| N
    B["lora_path · STRING"] -->|可选| N
    N -->|输出| Z["flux_models · TRAIN_FLUX_MODELS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_l` | `COMBO` | 下拉选项 |
| 必填 | `t5` | `COMBO` | 下拉选项 |
| 必填 | `transformer` | `COMBO` | 下拉选项 |
| 必填 | `vae` | `COMBO` | 下拉选项 |
| 可选 | `lora_path` | `STRING` | 接线输入 |
| 输出 1 | `flux_models` | `TRAIN_FLUX_MODELS` | — |

<a name="node-14"></a>

### Init Flux LoRA Training

工作流标识 `InitFluxLoRATraining`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Init Flux LoRA Training"]
    A["apply_t5_attn_mask · BOOLEAN<br/>attention_mode · COMBO<br/>blocks_to_swap · INT<br/>cache_latents · COMBO<br/>另有 24 项"] -->|必填| N
    B["T5_lr · FLOAT<br/>additional_args · STRING<br/>block_args · ARGS<br/>clip_l_lr · FLOAT<br/>另有 5 项"] -->|可选| N
    N -->|输出| Z["network_trainer · NETWORKTRAINER<br/>epochs_count · INT<br/>args · KOHYA_ARGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `apply_t5_attn_mask` | `BOOLEAN` | 布尔值 |
| 必填 | `attention_mode` | `COMBO` | 下拉选项 |
| 必填 | `blocks_to_swap` | `INT` | 整数 |
| 必填 | `cache_latents` | `COMBO` | 下拉选项 |
| 必填 | `cache_text_encoder_outputs` | `COMBO` | 下拉选项 |
| 必填 | `dataset` | `JSON` | — |
| 必填 | `discrete_flow_shift` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `flux_models` | `TRAIN_FLUX_MODELS` | — |
| 必填 | `fp8_base` | `BOOLEAN` | 布尔值 |
| 必填 | `gradient_dtype` | `COMBO` | 下拉选项 |
| 必填 | `guidance_scale` | `FLOAT` | 1.0 ～ 32.0 |
| 必填 | `highvram` | `BOOLEAN` | 布尔值 |
| 必填 | `learning_rate` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `logit_mean` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `logit_std` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `max_train_steps` | `INT` | 1 ～ 100000 |
| 必填 | `mode_scale` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `model_prediction_type` | `COMBO` | 下拉选项 |
| 必填 | `network_alpha` | `FLOAT` | 0.0 ～ 2048.0 |
| 必填 | `network_dim` | `INT` | 1 ～ 100000 |
| 必填 | `optimizer_settings` | `ARGS` | — |
| 必填 | `output_dir` | `STRING` | 文本 |
| 必填 | `output_name` | `STRING` | 文本 |
| 必填 | `sample_prompts` | `STRING` | 文本 |
| 必填 | `save_dtype` | `COMBO` | 下拉选项 |
| 必填 | `sigmoid_scale` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `timestep_sampling` | `COMBO` | 下拉选项 |
| 必填 | `weighting_scheme` | `COMBO` | 下拉选项 |
| 可选 | `T5_lr` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `additional_args` | `STRING` | 文本 |
| 可选 | `block_args` | `ARGS` | — |
| 可选 | `clip_l_lr` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `gradient_checkpointing` | `COMBO` | 下拉选项 |
| 可选 | `loss_args` | `ARGS` | — |
| 可选 | `network_config` | `NETWORK_CONFIG` | — |
| 可选 | `resume_args` | `ARGS` | — |
| 可选 | `train_text_encoder` | `COMBO` | 下拉选项 |
| 输出 1 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 2 | `epochs_count` | `INT` | 整数 |
| 输出 3 | `args` | `KOHYA_ARGS` | — |

<a name="node-15"></a>

### Init Flux Training

工作流标识 `InitFluxTraining`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Init Flux Training"]
    A["apply_t5_attn_mask · BOOLEAN<br/>attention_mode · COMBO<br/>blocks_to_swap · INT<br/>cache_latents · COMBO<br/>另有 26 项"] -->|必填| N
    B["additional_args · STRING<br/>resume_args · ARGS"] -->|可选| N
    N -->|输出| Z["network_trainer · NETWORKTRAINER<br/>epochs_count · INT<br/>args · KOHYA_ARGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `apply_t5_attn_mask` | `BOOLEAN` | 布尔值 |
| 必填 | `attention_mode` | `COMBO` | 下拉选项 |
| 必填 | `blocks_to_swap` | `INT` | 0 ～ 100 |
| 必填 | `cache_latents` | `COMBO` | 下拉选项 |
| 必填 | `cache_text_encoder_outputs` | `COMBO` | 下拉选项 |
| 必填 | `cpu_offload_checkpointing` | `BOOLEAN` | 布尔值 |
| 必填 | `dataset` | `JSON` | — |
| 必填 | `discrete_flow_shift` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `flux_models` | `TRAIN_FLUX_MODELS` | — |
| 必填 | `fp8_base` | `BOOLEAN` | 布尔值 |
| 必填 | `gradient_dtype` | `COMBO` | 下拉选项 |
| 必填 | `guidance_scale` | `FLOAT` | 1.0 ～ 32.0 |
| 必填 | `highvram` | `BOOLEAN` | 布尔值 |
| 必填 | `learning_rate` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `logit_mean` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `logit_std` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `loss_type` | `COMBO` | 下拉选项 |
| 必填 | `max_train_steps` | `INT` | 1 ～ 100000 |
| 必填 | `mode_scale` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `model_prediction_type` | `COMBO` | 下拉选项 |
| 必填 | `optimizer_fusing` | `COMBO` | 下拉选项 |
| 必填 | `optimizer_settings` | `ARGS` | — |
| 必填 | `output_dir` | `STRING` | 文本 |
| 必填 | `output_name` | `STRING` | 文本 |
| 必填 | `sample_prompts` | `STRING` | 文本 |
| 必填 | `save_dtype` | `COMBO` | 下拉选项 |
| 必填 | `sigmoid_scale` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `t5xxl_max_token_length` | `INT` | 64 ～ 4096 |
| 必填 | `timestep_sampling` | `COMBO` | 下拉选项 |
| 必填 | `weighting_scheme` | `COMBO` | 下拉选项 |
| 可选 | `additional_args` | `STRING` | 文本 |
| 可选 | `resume_args` | `ARGS` | — |
| 输出 1 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 2 | `epochs_count` | `INT` | 整数 |
| 输出 3 | `args` | `KOHYA_ARGS` | — |

<a name="node-16"></a>

### Optimizer Config

工作流标识 `OptimizerConfig`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Optimizer Config"]
    A["extra_optimizer_args · STRING<br/>lr_scheduler · COMBO<br/>lr_scheduler_num_cycles · INT<br/>lr_scheduler_power · FLOAT<br/>另有 4 项"] -->|必填| N
    N -->|输出| Z["optimizer_settings · ARGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `extra_optimizer_args` | `STRING` | 文本 |
| 必填 | `lr_scheduler` | `COMBO` | 下拉选项 |
| 必填 | `lr_scheduler_num_cycles` | `INT` | 整数 |
| 必填 | `lr_scheduler_power` | `FLOAT` | 浮点数 |
| 必填 | `lr_warmup_steps` | `INT` | 整数 |
| 必填 | `max_grad_norm` | `FLOAT` | 浮点数 |
| 必填 | `min_snr_gamma` | `FLOAT` | 浮点数 |
| 必填 | `optimizer_type` | `COMBO` | 下拉选项 |
| 输出 1 | `optimizer_settings` | `ARGS` | — |

<a name="node-17"></a>

### Optimizer Config Adafactor

工作流标识 `OptimizerConfigAdafactor`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Optimizer Config Adafactor"]
    A["clip_threshold · FLOAT<br/>extra_optimizer_args · STRING<br/>lr_scheduler · COMBO<br/>lr_scheduler_num_cycles · INT<br/>另有 7 项"] -->|必填| N
    N -->|输出| Z["optimizer_settings · ARGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_threshold` | `FLOAT` | 浮点数 |
| 必填 | `extra_optimizer_args` | `STRING` | 文本 |
| 必填 | `lr_scheduler` | `COMBO` | 下拉选项 |
| 必填 | `lr_scheduler_num_cycles` | `INT` | 整数 |
| 必填 | `lr_scheduler_power` | `FLOAT` | 浮点数 |
| 必填 | `lr_warmup_steps` | `INT` | 整数 |
| 必填 | `max_grad_norm` | `FLOAT` | 浮点数 |
| 必填 | `min_snr_gamma` | `FLOAT` | 浮点数 |
| 必填 | `relative_step` | `BOOLEAN` | 布尔值 |
| 必填 | `scale_parameter` | `BOOLEAN` | 布尔值 |
| 必填 | `warmup_init` | `BOOLEAN` | 布尔值 |
| 输出 1 | `optimizer_settings` | `ARGS` | — |

<a name="node-18"></a>

### Optimizer Config Prodigy

工作流标识 `OptimizerConfigProdigy`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Optimizer Config Prodigy"]
    A["decouple · BOOLEAN<br/>extra_optimizer_args · STRING<br/>lr_scheduler · COMBO<br/>lr_scheduler_num_cycles · INT<br/>另有 6 项"] -->|必填| N
    N -->|输出| Z["optimizer_settings · ARGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `decouple` | `BOOLEAN` | 布尔值 |
| 必填 | `extra_optimizer_args` | `STRING` | 文本 |
| 必填 | `lr_scheduler` | `COMBO` | 下拉选项 |
| 必填 | `lr_scheduler_num_cycles` | `INT` | 整数 |
| 必填 | `lr_scheduler_power` | `FLOAT` | 浮点数 |
| 必填 | `lr_warmup_steps` | `INT` | 整数 |
| 必填 | `max_grad_norm` | `FLOAT` | 浮点数 |
| 必填 | `min_snr_gamma` | `FLOAT` | 浮点数 |
| 必填 | `use_bias_correction` | `BOOLEAN` | 布尔值 |
| 必填 | `weight_decay` | `FLOAT` | 浮点数 |
| 输出 1 | `optimizer_settings` | `ARGS` | — |

<a name="node-19"></a>

### Optimizer Config ProdigyPlusScheduleFree

工作流标识 `OptimizerConfigProdigyPlusScheduleFree`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["Optimizer Config ProdigyPlusScheduleFree"]
    A["d0 · FLOAT<br/>d_coef · FLOAT<br/>extra_optimizer_args · STRING<br/>lr · FLOAT<br/>另有 12 项"] -->|必填| N
    N -->|输出| Z["optimizer_settings · ARGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `d0` | `FLOAT` | 浮点数 |
| 必填 | `d_coef` | `FLOAT` | 浮点数 |
| 必填 | `extra_optimizer_args` | `STRING` | 文本 |
| 必填 | `lr` | `FLOAT` | 浮点数 |
| 必填 | `max_grad_norm` | `FLOAT` | 浮点数 |
| 必填 | `min_snr_gamma` | `FLOAT` | 浮点数 |
| 必填 | `prodigy_steps` | `INT` | 整数 |
| 必填 | `split_groups` | `BOOLEAN` | 布尔值 |
| 必填 | `stochastic_rounding` | `BOOLEAN` | 布尔值 |
| 必填 | `use_adopt` | `BOOLEAN` | 布尔值 |
| 必填 | `use_bias_correction` | `BOOLEAN` | 布尔值 |
| 必填 | `use_cautious` | `BOOLEAN` | 布尔值 |
| 必填 | `use_focus `（末尾含一个空格） | `BOOLEAN` | 布尔值 |
| 必填 | `use_grams` | `BOOLEAN` | 布尔值 |
| 必填 | `use_orthograd` | `BOOLEAN` | 布尔值 |
| 必填 | `use_stableadamw` | `BOOLEAN` | 布尔值 |
| 输出 1 | `optimizer_settings` | `ARGS` | — |

<a name="node-20"></a>

### SD3 Train Validation Settings

工作流标识 `SD3TrainValidationSettings`　·　菜单 `FluxTrainer`

```mermaid
flowchart LR
    N["SD3 Train Validation Settings"]
    A["guidance_scale · FLOAT<br/>height · INT<br/>seed · INT<br/>steps · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["validation_settings · VALSETTINGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `guidance_scale` | `FLOAT` | 1.0 ～ 32.0 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 256 |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 输出 1 | `validation_settings` | `VALSETTINGS` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
