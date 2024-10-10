## Current

| Tag type | CBOR value encoding | !CBOR value encoding |
| -- | -- | -- |
| usual | val | bstr(val) |
| TN | bstr(val) | bstr(bstr(val)) |

wasteful but regular

## TN MUST bstr

| Tag type | CBOR value encoding | !CBOR value encoding |
| -- | -- | -- |
| usual | val | bstr(val) |
| TN | bstr(val) | bstr(val) |

less wasteful but irregular

## Ideal (TN MAY bstr)

| Tag type | CBOR value encoding | !CBOR value encoding |
| -- | -- | -- |
| usual | val | bstr(val) |
| TN | val | bstr(val) |

less wasteful and regular
