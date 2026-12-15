# FluxTrainer · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### FluxTrainer

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Extract Flux LoRA](ports-01.md#node-1) | `ExtractFluxLoRA` | 10 / 0 | `STRING` |
| [Flux Kohya Inference Sampler](ports-01.md#node-2) | `FluxKohyaInferenceSampler` | 11 / 0 | `IMAGE` |
| [Flux LoRA Train End](ports-01.md#node-3) | `FluxTrainEnd` | 2 / 0 | `STRING` |
| [Flux Train And Validate Loop](ports-01.md#node-4) | `FluxTrainAndValidateLoop` | 3 / 1 | `NETWORKTRAINER` · `INT` |
| [Flux Train Block Select](ports-01.md#node-5) | `FluxTrainBlockSelect` | 1 / 0 | `ARGS` |
| [Flux Train Loop](ports-01.md#node-6) | `FluxTrainLoop` | 2 / 0 | `NETWORKTRAINER` · `INT` |
| [Flux Train Resume](ports-01.md#node-7) | `FluxTrainResume` | 2 / 0 | `ARGS` |
| [Flux Train Save LoRA](ports-01.md#node-8) | `FluxTrainSave` | 3 / 0 | `NETWORKTRAINER` · `STRING` · `INT` |
| [Flux Train Save Model](ports-01.md#node-9) | `FluxTrainSaveModel` | 3 / 0 | `NETWORKTRAINER` · `STRING` · `INT` |
| [Flux Train Validate](ports-01.md#node-10) | `FluxTrainValidate` | 1 / 1 | `NETWORKTRAINER` · `IMAGE` |
| [Flux Train Validation Settings](ports-02.md#node-11) | `FluxTrainValidationSettings` | 8 / 0 | `VALSETTINGS` |
| [Flux Trainer Loss Config](ports-02.md#node-12) | `FluxTrainerLossConfig` | 4 / 0 | `ARGS` |
| [FluxTrain ModelSelect](ports-02.md#node-13) | `FluxTrainModelSelect` | 4 / 1 | `TRAIN_FLUX_MODELS` |
| [Init Flux LoRA Training](ports-02.md#node-14) | `InitFluxLoRATraining` | 28 / 9 | `NETWORKTRAINER` · `INT` · `KOHYA_ARGS` |
| [Init Flux Training](ports-02.md#node-15) | `InitFluxTraining` | 30 / 2 | `NETWORKTRAINER` · `INT` · `KOHYA_ARGS` |
| [Optimizer Config](ports-02.md#node-16) | `OptimizerConfig` | 8 / 0 | `ARGS` |
| [Optimizer Config Adafactor](ports-02.md#node-17) | `OptimizerConfigAdafactor` | 11 / 0 | `ARGS` |
| [Optimizer Config Prodigy](ports-02.md#node-18) | `OptimizerConfigProdigy` | 10 / 0 | `ARGS` |
| [Optimizer Config ProdigyPlusScheduleFree](ports-02.md#node-19) | `OptimizerConfigProdigyPlusScheduleFree` | 16 / 0 | `ARGS` |
| [SD3 Train Validation Settings](ports-02.md#node-20) | `SD3TrainValidationSettings` | 5 / 0 | `VALSETTINGS` |
| [Train Dataset Regularization](ports-03.md#node-21) | `TrainDatasetRegularization` | 3 / 0 | `JSON` |
| [Train Network Config](ports-03.md#node-22) | `TrainNetworkConfig` | 4 / 0 | `NETWORK_CONFIG` |
| [TrainDatasetAdd](ports-03.md#node-23) | `TrainDatasetAdd` | 11 / 1 | `JSON` |
| [TrainDatasetGeneralConfig](ports-03.md#node-24) | `TrainDatasetGeneralConfig` | 5 / 2 | `JSON` |
| [Upload To HuggingFace](ports-03.md#node-25) | `UploadToHuggingFace` | 5 / 1 | `NETWORKTRAINER` · `STRING` |
| [Visualize Loss](ports-03.md#node-26) | `VisualizeLoss` | 7 / 0 | `IMAGE` · `FLOAT` |

<a name="group-2"></a>

### FluxTrainer/SD3

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Init SD3 LoRA Training](ports-03.md#node-27) | `InitSD3LoRATraining` | 24 / 4 | `NETWORKTRAINER` · `INT` · `KOHYA_ARGS` |
| [SD3 Model Select](ports-03.md#node-28) | `SD3ModelSelect` | 4 / 1 | `TRAIN_SD3_MODELS` |

<a name="group-3"></a>

### FluxTrainer/SDXL

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Init SDXL LoRA Training](ports-03.md#node-29) | `InitSDXLLoRATraining` | 23 / 5 | `NETWORKTRAINER` · `INT` · `KOHYA_ARGS` |
| [SDXL Model Select](ports-03.md#node-30) | `SDXLModelSelect` | 1 / 1 | `TRAIN_SDXL_MODELS` |
| [SDXL Train Validate](ports-04.md#node-31) | `SDXLTrainValidate` | 1 / 1 | `NETWORKTRAINER` · `IMAGE` |
| [SDXL Train Validation Settings](ports-04.md#node-32) | `SDXLTrainValidationSettings` | 6 / 0 | `VALSETTINGS` |
