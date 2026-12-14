# ComfyUI-FluxTrainer · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SDXL Train Validate](#node-31) | `SDXLTrainValidate` | 1 / 1 | `NETWORKTRAINER` · `IMAGE` |
| [SDXL Train Validation Settings](#node-32) | `SDXLTrainValidationSettings` | 6 / 0 | `VALSETTINGS` |

<a name="node-31"></a>

### SDXL Train Validate

工作流标识 `SDXLTrainValidate`　·　菜单 `FluxTrainer/SDXL`

```mermaid
flowchart LR
    N["SDXL Train Validate"]
    A["network_trainer · NETWORKTRAINER"] -->|必填| N
    B["validation_settings · VALSETTINGS"] -->|可选| N
    N -->|输出| Z["network_trainer · NETWORKTRAINER<br/>validation_images · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `network_trainer` | `NETWORKTRAINER` | — |
| 可选 | `validation_settings` | `VALSETTINGS` | — |
| 输出 1 | `network_trainer` | `NETWORKTRAINER` | — |
| 输出 2 | `validation_images` | `IMAGE` | 图像批次 |

<a name="node-32"></a>

### SDXL Train Validation Settings

工作流标识 `SDXLTrainValidationSettings`　·　菜单 `FluxTrainer/SDXL`

```mermaid
flowchart LR
    N["SDXL Train Validation Settings"]
    A["guidance_scale · FLOAT<br/>height · INT<br/>sampler · COMBO<br/>seed · INT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["validation_settings · VALSETTINGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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
