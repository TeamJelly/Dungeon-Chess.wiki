## Common Text UI

### CommonData.Size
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
| UsableButton | Boolean | - |

### Methods
| name | parameters | returns | comments |
| ---- | ---- | -------- | -------- | 
| ChangeSize | CommonData.Size size | - | - |
| ShowFrame  | - | - | FrameAlpha → max |
| HideFrame  | - | - | FameAlpha → min |
| ShowText  | - | - | TextAlpha → max |
| HideText  | - | - | TextAlpha → min |
| EnableButton  | - | - | 버튼 기능 활성화 |
| DisableButton  | - | - | 버튼 기능 비활성화 |

## Common Image UI

### CommonData.Size
| name | width | height| comments |
| ---- | ----- | ----- | -------- |
| XS | 80 | 80 | 아이템, 스킬 |
| S  | 180 | 180 | 아바타 |
| M  | 600 | 300 | 가로가 긴 이미지 |
| L  | 300 | 600 | 세로가 긴 이미지 |
| XL | screensize | screensize | Full Illust |

### Getter / Setter
| name | type | domain |
| ---- | ---- | -------- |
| Text  | string  | - |
| Size  | CommonData.Size | XL, S, M, L, XL |
| TextAlpha | Float | 0f - 1f |
| ImageAlpha | Float | 0f - 1f |
| IsButton | Boolean | - |
| UsableButton | Boolean | - |

### Methods
| name | parameters | returns | comments |
| ---- | ---- | -------- | -------- | 
| ChangeSize | CommonData.Size size | - | - |
| ShowImage  | - | - | ImageAlpha → max |
| HideImage  | - | - | ImageAlpha → min |
| ShowText  | - | - | TextAlpha → max |
| HideText  | - | - | TextAlpha → min |
| EnableButton  | - | - | 버튼 기능 활성화 |
| DisableButton  | - | - | 버튼 기능 비활성화 |