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
| FrameAlpha | Float | 0f - 1f |
| IsButton | Boolean | - |

### Methods
| name | parameters | returns | comments |
| ---- | ---- | -------- | -------- | 
| ChangeSize | CommonData.Size size | - | - |
| ShowFrame  | - | - | FrameAlpha → max |
| HideFrame  | - | - | FameAlpha → min |
| ShowText  | - | - | TextAlpha → max |
| HideText  | - | - | TextAlpha → min |
| ActiveButton  | - | - | 버튼 기능 활성화 |
| DisableButton  | - | - | 버튼 기능 비활성화 |