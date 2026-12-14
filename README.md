<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="FluxTrainer · 训练微调模型并定期生成验证图"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/032-loss-options.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

将 FLUX 模型和 LoRA 训练拆成数据与优化器配置、训练循环、验证和保存等步骤。可定期用固定提示词查看训练效果，也可从已保存的进度继续训练。

## 使用示例

![配置数据与优化器 → 初始化LoRA训练 → 定期生成验证图 → 保存训练权重](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.7**　·　**32** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-fluxtrainer-offline@1.0.7 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Extract Flux LoRA**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Extract Flux LoRA](docs-cn/ports-01.md#node-1) | `ExtractFluxLoRA` | 10 / 0 | `STRING` |
| [Flux Kohya Inference Sampler](docs-cn/ports-01.md#node-2) | `FluxKohyaInferenceSampler` | 11 / 0 | `IMAGE` |
| [Flux LoRA Train End](docs-cn/ports-01.md#node-3) | `FluxTrainEnd` | 2 / 0 | `STRING` |
| [Flux Train And Validate Loop](docs-cn/ports-01.md#node-4) | `FluxTrainAndValidateLoop` | 3 / 1 | `NETWORKTRAINER` · `INT` |
| [Flux Train Block Select](docs-cn/ports-01.md#node-5) | `FluxTrainBlockSelect` | 1 / 0 | `ARGS` |
| [Flux Train Loop](docs-cn/ports-01.md#node-6) | `FluxTrainLoop` | 2 / 0 | `NETWORKTRAINER` · `INT` |
| [Flux Train Resume](docs-cn/ports-01.md#node-7) | `FluxTrainResume` | 2 / 0 | `ARGS` |
| [Flux Train Save LoRA](docs-cn/ports-01.md#node-8) | `FluxTrainSave` | 3 / 0 | `NETWORKTRAINER` · `STRING` · `INT` |
| [Flux Train Save Model](docs-cn/ports-01.md#node-9) | `FluxTrainSaveModel` | 3 / 0 | `NETWORKTRAINER` · `STRING` · `INT` |
| [Flux Train Validate](docs-cn/ports-01.md#node-10) | `FluxTrainValidate` | 1 / 1 | `NETWORKTRAINER` · `IMAGE` |
| [Flux Train Validation Settings](docs-cn/ports-02.md#node-11) | `FluxTrainValidationSettings` | 8 / 0 | `VALSETTINGS` |
| [Flux Trainer Loss Config](docs-cn/ports-02.md#node-12) | `FluxTrainerLossConfig` | 4 / 0 | `ARGS` |
| [FluxTrain ModelSelect](docs-cn/ports-02.md#node-13) | `FluxTrainModelSelect` | 4 / 1 | `TRAIN_FLUX_MODELS` |
| [Init Flux LoRA Training](docs-cn/ports-02.md#node-14) | `InitFluxLoRATraining` | 28 / 9 | `NETWORKTRAINER` · `INT` · `KOHYA_ARGS` |
| [Init Flux Training](docs-cn/ports-02.md#node-15) | `InitFluxTraining` | 30 / 2 | `NETWORKTRAINER` · `INT` · `KOHYA_ARGS` |
| [Optimizer Config](docs-cn/ports-02.md#node-16) | `OptimizerConfig` | 8 / 0 | `ARGS` |
| [Optimizer Config Adafactor](docs-cn/ports-02.md#node-17) | `OptimizerConfigAdafactor` | 11 / 0 | `ARGS` |
| [Optimizer Config Prodigy](docs-cn/ports-02.md#node-18) | `OptimizerConfigProdigy` | 10 / 0 | `ARGS` |
| [Optimizer Config ProdigyPlusScheduleFree](docs-cn/ports-02.md#node-19) | `OptimizerConfigProdigyPlusScheduleFree` | 16 / 0 | `ARGS` |
| [SD3 Train Validation Settings](docs-cn/ports-02.md#node-20) | `SD3TrainValidationSettings` | 5 / 0 | `VALSETTINGS` |
| [Train Dataset Regularization](docs-cn/ports-03.md#node-21) | `TrainDatasetRegularization` | 3 / 0 | `JSON` |
| [Train Network Config](docs-cn/ports-03.md#node-22) | `TrainNetworkConfig` | 4 / 0 | `NETWORK_CONFIG` |
| [TrainDatasetAdd](docs-cn/ports-03.md#node-23) | `TrainDatasetAdd` | 11 / 1 | `JSON` |
| [TrainDatasetGeneralConfig](docs-cn/ports-03.md#node-24) | `TrainDatasetGeneralConfig` | 5 / 2 | `JSON` |
| [Upload To HuggingFace](docs-cn/ports-03.md#node-25) | `UploadToHuggingFace` | 5 / 1 | `NETWORKTRAINER` · `STRING` |
| [Visualize Loss](docs-cn/ports-03.md#node-26) | `VisualizeLoss` | 7 / 0 | `IMAGE` · `FLOAT` |
| [Init SD3 LoRA Training](docs-cn/ports-03.md#node-27) | `InitSD3LoRATraining` | 24 / 4 | `NETWORKTRAINER` · `INT` · `KOHYA_ARGS` |
| [SD3 Model Select](docs-cn/ports-03.md#node-28) | `SD3ModelSelect` | 4 / 1 | `TRAIN_SD3_MODELS` |
| [Init SDXL LoRA Training](docs-cn/ports-03.md#node-29) | `InitSDXLLoRATraining` | 23 / 5 | `NETWORKTRAINER` · `INT` · `KOHYA_ARGS` |
| [SDXL Model Select](docs-cn/ports-03.md#node-30) | `SDXLModelSelect` | 1 / 1 | `TRAIN_SDXL_MODELS` |
| [SDXL Train Validate](docs-cn/ports-04.md#node-31) | `SDXLTrainValidate` | 1 / 1 | `NETWORKTRAINER` · `IMAGE` |
| [SDXL Train Validation Settings](docs-cn/ports-04.md#node-32) | `SDXLTrainValidationSettings` | 6 / 0 | `VALSETTINGS` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE.md)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-fluxtrainer-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-FluxTrainer](https://github.com/kijai/ComfyUI-FluxTrainer) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`3` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `18` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `8` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
