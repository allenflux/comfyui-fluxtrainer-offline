# FluxTrainer

简体中文 · [English](README.en.md)

## 简介

将 FLUX 模型和 LoRA 训练拆成数据与优化器配置、训练循环、验证和保存等步骤。

**主要功能**

- 分别配置数据集、优化器和训练参数
- 按不同步数间隔保存权重和生成验证图
- 支持从已保存的进度恢复训练

<details>
<summary>常用参数的可选值</summary>

- [Init Flux LoRA Training](docs-cn/ports-02.md#node-14) · `attention_mode`  
  `sdpa` · `xformers` · `disabled`
- [Init Flux LoRA Training](docs-cn/ports-02.md#node-14) · `gradient_dtype`  
  `fp32` · `fp16` · `bf16`
- [Init Flux LoRA Training](docs-cn/ports-02.md#node-14) · `save_dtype`  
  `fp32` · `fp16` · `bf16` · `fp8_e4m3fn` · `fp8_e5m2`

</details>

<a name="catalog"></a>

[查看全部 32 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>训练并验证 LoRA 权重</summary>

配置训练数据和优化器后，使用固定提示词定期生成验证图。对照不同训练阶段的输出，选择合适的权重保存，或从已有进度继续训练。

相关节点　[Optimizer Config](docs-cn/ports-02.md#node-16) · [Init Flux LoRA Training](docs-cn/ports-02.md#node-14) · [Flux Train And Validate Loop](docs-cn/ports-01.md#node-4) · [Flux Train Save LoRA](docs-cn/ports-01.md#node-8)

![训练并验证 LoRA 权重](docs-cn/art/workflow.svg)

![Optimizer Config 接线图](docs-cn/art/node-016.svg)

</details>

<details>
<summary>Huber 损失配置</summary>

用 `constant` 调度方式构建 Huber 损失配置，设置 `huber_c=0.25` 和 `huber_scale=1.75`。

示例节点　[Flux Trainer Loss Config](docs-cn/ports-02.md#node-12)

![Huber 损失配置](docs-cn/art/node-012.svg)

</details>

## ComfyUI 工作流

[Huber 损失配置 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/032-loss-options.json)

预览文本应包含 `"huber_scale": 1.75`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-fluxtrainer-offline@1.0.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Flux Train And Validate Loop`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE.md)

<a name="original"></a>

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
