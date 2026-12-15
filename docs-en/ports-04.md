# FluxTrainer · Node reference

[Node index](nodes.md) · [Previous](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [SDXL Train Validate](#node-31) | `SDXLTrainValidate` | 1 / 1 | `NETWORKTRAINER` · `IMAGE` |
| [SDXL Train Validation Settings](#node-32) | `SDXLTrainValidationSettings` | 6 / 0 | `VALSETTINGS` |

<a name="node-31"></a>

### SDXL Train Validate

Workflow ID `SDXLTrainValidate` · Menu `FluxTrainer/SDXL`

![SDXL Train Validate · wiring diagram](../docs-cn/art/node-031.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `network_trainer` | `NETWORKTRAINER` | — |
| Optional | `validation_settings` | `VALSETTINGS` | — |
| Output 1 | `network_trainer` | `NETWORKTRAINER` | — |
| Output 2 | `validation_images` | `IMAGE` | Image batch |

<a name="node-32"></a>

### SDXL Train Validation Settings

Workflow ID `SDXLTrainValidationSettings` · Menu `FluxTrainer/SDXL`

![SDXL Train Validation Settings · wiring diagram](../docs-cn/art/node-032.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `guidance_scale` | `FLOAT` | 1.0 to 32.0 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `sampler` | `COMBO` | Dropdown |
| Required | `seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 256 |
| Required | `width` | `INT` | 64 to 4096 |
| Output 1 | `validation_settings` | `VALSETTINGS` | — |

[Node index](nodes.md) · [Previous](ports-03.md)
