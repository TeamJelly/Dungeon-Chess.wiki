# Common UI Document

## Common Text UI

### Size
| name | width | height|
| ---- | ----- | ----- |
| XS | 180 | 90 |
| S  | 256 | 142 |
| M  | 320 | 180 |
| L  | 416 | 234 |
| XL | 512 | 288 |

### Getter / Setter
| name | type | domain |
| ---- | ---- | -------- |
| Text  | string  | - |
| Size  | CommonData.Size | XL, S, M, L, XL |
| TextAlpha | Float | 0f - 1f |
| ImageAlpha | Float | 0f - 1f |
| IsButton | Boolean | - |

### Methods
| name | parameters | returns |
| ---- | ---- | -------- |
| ChangeSize | CommonData.Size size | - |
| ShowFrame  | - | - |
| HideFrame  | - | - |
| ShowText  | - | - |
| HideText  | - | - |
| ActiveButton  | - | - |
| DisableButton  | - | - |