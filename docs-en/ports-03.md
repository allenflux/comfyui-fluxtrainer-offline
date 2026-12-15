# FluxTrainer · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `TrainDatasetRegularization` · Menu `FluxTrainer`

![Train Dataset Regularization · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `class_tokens` | `STRING` | Text |
| Required | `dataset_path` | `STRING` | Text |
| Required | `num_repeats` | `INT` | Integer |
| Output 1 | `subset` | `JSON` | — |

<a name="node-22"></a>

### Train Network Config

Workflow ID `TrainNetworkConfig` · Menu `FluxTrainer`

![Train Network Config · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `extra_network_args` | `STRING` | Text |
| Required | `factor` | `INT` | -1 to 16 |
| Required | `lycoris_preset` | `COMBO` | Dropdown |
| Required | `network_type` | `COMBO` | Dropdown |
| Output 1 | `network_config` | `NETWORK_CONFIG` | — |

<a name="node-23"></a>

### TrainDatasetAdd

Workflow ID `TrainDatasetAdd` · Menu `FluxTrainer`

![TrainDatasetAdd · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `batch_size` | `INT` | Integer |
| Required | `bucket_no_upscale` | `BOOLEAN` | Boolean |
| Required | `class_tokens` | `STRING` | Text |
| Required | `dataset_config` | `JSON` | — |
| Required | `dataset_path` | `STRING` | Text |
| Required | `enable_bucket` | `BOOLEAN` | Boolean |
| Required | `height` | `INT` | Integer |
| Required | `max_bucket_reso` | `INT` | 64 to 4096 |
| Required | `min_bucket_reso` | `INT` | 64 to 4096 |
| Required | `num_repeats` | `INT` | Integer |
| Required | `width` | `INT` | Integer |
| Optional | `regularization` | `JSON` | — |
| Output 1 | `dataset` | `JSON` | — |

<a name="node-24"></a>

### TrainDatasetGeneralConfig

Workflow ID `TrainDatasetGeneralConfig` · Menu `FluxTrainer`

![TrainDatasetGeneralConfig · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `alpha_mask` | `BOOLEAN` | Boolean |
| Required | `caption_dropout_rate` | `FLOAT` | 0.0 to 1.0 |
| Required | `color_aug` | `BOOLEAN` | Boolean |
| Required | `flip_aug` | `BOOLEAN` | Boolean |
| Required | `shuffle_caption` | `BOOLEAN` | Boolean |
| Optional | `caption_extension` | `STRING` | Text |
| Optional | `reset_on_queue` | `BOOLEAN` | Boolean |
| Output 1 | `dataset_general` | `JSON` | — |

<a name="node-25"></a>

### Upload To HuggingFace

Workflow ID `UploadToHuggingFace` · Menu `FluxTrainer`

![Upload To HuggingFace · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `network_trainer` | `NETWORKTRAINER` | — |
| Required | `private` | `BOOLEAN` | Boolean |
| Required | `repo_id` | `STRING` | Text |
| Required | `revision` | `STRING` | Text |
| Required | `source_path` | `STRING` | Text |
| Optional | `token` | `STRING` | Text |
| Output 1 | `network_trainer` | `NETWORKTRAINER` | — |
| Output 2 | `status` | `STRING` | Text |

<a name="node-26"></a>

### Visualize Loss

Workflow ID `VisualizeLoss` · Menu `FluxTrainer`

![Visualize Loss · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `height` | `INT` | 256 to 4096 |
| Required | `log_scale` | `BOOLEAN` | Boolean |
| Required | `network_trainer` | `NETWORKTRAINER` | — |
| Required | `normalize_y` | `BOOLEAN` | Boolean |
| Required | `plot_style` | `COMBO` | Dropdown |
| Required | `width` | `INT` | 256 to 4096 |
| Required | `window_size` | `INT` | 0 to 10000 |
| Output 1 | `plot` | `IMAGE` | Image batch |
| Output 2 | `loss_list` | `FLOAT` | Float |

<a name="node-27"></a>

### Init SD3 LoRA Training

Workflow ID `InitSD3LoRATraining` · Menu `FluxTrainer/SD3`

![Init SD3 LoRA Training · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `T5_lr` | `FLOAT` | 0.0 to 10.0 |
| Required | `attention_mode` | `COMBO` | Dropdown |
| Required | `blocks_to_swap` | `INT` | 0 to 100 |
| Required | `cache_latents` | `COMBO` | Dropdown |
| Required | `cache_text_encoder_outputs` | `COMBO` | Dropdown |
| Required | `clip_g_lr` | `FLOAT` | 0.0 to 10.0 |
| Required | `clip_l_lr` | `FLOAT` | 0.0 to 10.0 |
| Required | `dataset` | `JSON` | — |
| Required | `fp8_base` | `BOOLEAN` | Boolean |
| Required | `gradient_checkpointing` | `COMBO` | Dropdown |
| Required | `gradient_dtype` | `COMBO` | Dropdown |
| Required | `highvram` | `BOOLEAN` | Boolean |
| Required | `learning_rate` | `FLOAT` | 0.0 to 10.0 |
| Required | `max_train_steps` | `INT` | 1 to 100000 |
| Required | `network_alpha` | `FLOAT` | 0.0 to 2048.0 |
| Required | `network_dim` | `INT` | 1 to 2048 |
| Required | `optimizer_settings` | `ARGS` | — |
| Required | `output_dir` | `STRING` | Text |
| Required | `output_name` | `STRING` | Text |
| Required | `sample_prompts` | `STRING` | Text |
| Required | `save_dtype` | `COMBO` | Dropdown |
| Required | `sd3_models` | `TRAIN_SD3_MODELS` | — |
| Required | `train_text_encoder` | `COMBO` | Dropdown |
| Required | `training_shift ` (includes one trailing space) | `FLOAT` | 0.0 to 10.0 |
| Optional | `additional_args` | `STRING` | Text |
| Optional | `block_args` | `ARGS` | — |
| Optional | `loss_args` | `ARGS` | — |
| Optional | `resume_args` | `ARGS` | — |
| Output 1 | `network_trainer` | `NETWORKTRAINER` | — |
| Output 2 | `epochs_count` | `INT` | Integer |
| Output 3 | `args` | `KOHYA_ARGS` | — |

<a name="node-28"></a>

### SD3 Model Select

Workflow ID `SD3ModelSelect` · Menu `FluxTrainer/SD3`

![SD3 Model Select · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_g` | `COMBO` | Dropdown |
| Required | `clip_l` | `COMBO` | Dropdown |
| Required | `t5` | `COMBO` | Dropdown |
| Required | `transformer` | `COMBO` | Dropdown |
| Optional | `lora_path` | `STRING` | Connected input |
| Output 1 | `sd3_models` | `TRAIN_SD3_MODELS` | — |

<a name="node-29"></a>

### Init SDXL LoRA Training

Workflow ID `InitSDXLLoRATraining` · Menu `FluxTrainer/SDXL`

![Init SDXL LoRA Training · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `SDXL_models` | `TRAIN_SDXL_MODELS` | — |
| Required | `attention_mode` | `COMBO` | Dropdown |
| Required | `blocks_to_swap` | `INT` | 0 to 100 |
| Required | `cache_latents` | `COMBO` | Dropdown |
| Required | `cache_text_encoder_outputs` | `COMBO` | Dropdown |
| Required | `clip_g_lr` | `FLOAT` | 0.0 to 10.0 |
| Required | `clip_l_lr` | `FLOAT` | 0.0 to 10.0 |
| Required | `dataset` | `JSON` | — |
| Required | `fp8_base` | `BOOLEAN` | Boolean |
| Required | `gradient_checkpointing` | `COMBO` | Dropdown |
| Required | `gradient_dtype` | `COMBO` | Dropdown |
| Required | `highvram` | `BOOLEAN` | Boolean |
| Required | `learning_rate` | `FLOAT` | 0.0 to 10.0 |
| Required | `max_train_steps` | `INT` | 1 to 100000 |
| Required | `network_alpha` | `FLOAT` | 0.0 to 2048.0 |
| Required | `network_dim` | `INT` | 1 to 100000 |
| Required | `optimizer_settings` | `ARGS` | — |
| Required | `output_dir` | `STRING` | Text |
| Required | `output_name` | `STRING` | Text |
| Required | `sample_prompts_neg` | `STRING` | Text |
| Required | `sample_prompts_pos` | `STRING` | Text |
| Required | `save_dtype` | `COMBO` | Dropdown |
| Required | `train_text_encoder` | `COMBO` | Dropdown |
| Optional | `additional_args` | `STRING` | Text |
| Optional | `block_args` | `ARGS` | — |
| Optional | `loss_args` | `ARGS` | — |
| Optional | `network_config` | `NETWORK_CONFIG` | — |
| Optional | `resume_args` | `ARGS` | — |
| Output 1 | `network_trainer` | `NETWORKTRAINER` | — |
| Output 2 | `epochs_count` | `INT` | Integer |
| Output 3 | `args` | `KOHYA_ARGS` | — |

<a name="node-30"></a>

### SDXL Model Select

Workflow ID `SDXLModelSelect` · Menu `FluxTrainer/SDXL`

![SDXL Model Select · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `checkpoint` | `COMBO` | Dropdown |
| Optional | `lora_path` | `STRING` | Connected input |
| Output 1 | `sdxl_models` | `TRAIN_SDXL_MODELS` | — |

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)
