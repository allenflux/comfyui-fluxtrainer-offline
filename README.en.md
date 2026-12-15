# FluxTrainer

[简体中文](README.md) · English

## About

Train FLUX models and LoRAs in ComfyUI. Schedule validation images, save weights and resume training from a checkpoint.

**Features**

- Configure datasets, optimizers and training settings independently
- Schedule checkpoints and validation images at separate intervals
- Resume training from a saved checkpoint

<details>
<summary>Supported options for common parameters</summary>

- [Init Flux LoRA Training](docs-en/ports-02.md#node-14) · `attention_mode`  
  `sdpa` · `xformers` · `disabled`
- [Init Flux LoRA Training](docs-en/ports-02.md#node-14) · `gradient_dtype`  
  `fp32` · `fp16` · `bf16`
- [Init Flux LoRA Training](docs-en/ports-02.md#node-14) · `save_dtype`  
  `fp32` · `fp16` · `bf16` · `fp8_e4m3fn` · `fp8_e5m2`

</details>

<a name="catalog"></a>

[Browse all 32 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Train and validate a LoRA</summary>

1. Configure data and optimizer.
2. Initialize LoRA training.
3. Generate periodic validation images.
4. Save the trained weights.

Nodes · [Optimizer Config](docs-en/ports-02.md#node-16) · [Init Flux LoRA Training](docs-en/ports-02.md#node-14) · [Flux Train And Validate Loop](docs-en/ports-01.md#node-4) · [Flux Train Save LoRA](docs-en/ports-01.md#node-8)

![Train and validate a LoRA (Chinese diagram)](docs-cn/art/workflow.svg)

![Optimizer Config wiring diagram](docs-cn/art/node-016.svg)

</details>

<details>
<summary>Huber loss settings</summary>

The Huber loss configuration uses a `constant` schedule with `huber_c=0.25` and `huber_scale=1.75`.

Example node · [Flux Trainer Loss Config](docs-en/ports-02.md#node-12)

![Huber loss settings](docs-cn/art/node-012.svg)

</details>

## ComfyUI workflow

[Huber loss settings · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/032-loss-options.json)

The preview should contain `"huber_scale": 1.75`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-fluxtrainer-offline@1.0.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Flux Train And Validate Loop`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE.md) · [Original documentation](README.md#original)
