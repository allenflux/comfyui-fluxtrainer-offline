# FluxTrainer · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SDXL Train Validate](#node-31) | `SDXLTrainValidate` | 1 / 1 | `NETWORKTRAINER` · `IMAGE` |
| [SDXL Train Validation Settings](#node-32) | `SDXLTrainValidationSettings` | 6 / 0 | `VALSETTINGS` |

<a name="node-31"></a>

### SDXL Train Validate

工作流标识 `SDXLTrainValidate`　·　菜单 `FluxTrainer/SDXL`

![SDXL Train Validate · 接线图](art/node-031.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `network_trainer` | `NETWORKTRAINER` | — |
| 可选 | `validation_settings` | `VALSETTINGS` | — |
| 输出 1 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 2 | `validation_images` | `IMAGE` | 图像批次 |

<a name="node-32"></a>

### SDXL Train Validation Settings

工作流标识 `SDXLTrainValidationSettings`　·　菜单 `FluxTrainer/SDXL`

![SDXL Train Validation Settings · 接线图](art/node-032.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `guidance_scale` | `FLOAT` | 1.0 ～ 32.0 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `sampler` | `COMBO` | 下拉选项 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 256 |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 输出 1 | `validation_settings` | `VALSETTINGS` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)
