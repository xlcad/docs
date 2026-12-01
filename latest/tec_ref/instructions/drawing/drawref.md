# ^^DRAWREF

Draws the contents defined in a referenced Excel worksheet.

## Category

Drawing instructions

## Parameters

| Ordinal | Name | Description | Type | Required | Allowed values |
|---|---|---|---|---|---|
| 1 | Reference | Specifies the identifier of the reference to draw. | [Text](../../types/text.md) | Yes | See [Text](../../types/text.md) allowed values. |
| 2 | X | Specifies the X coordinate of the point where the reference origin is positioned. | [Decimal](../../types/decimal.md) | Yes | See [Decimal](../../types/decimal.md) allowed values. |
| 3 | Y | Specifies the Y coordinate of the point where the reference origin is positioned. | [Decimal](../../types/decimal.md) | Yes | See [Decimal](../../types/decimal.md) allowed values. |
| 4 | Scale | Specifies the scale factor applied to the reference. | [Decimal](../../types/decimal.md) | Yes | Not equal to 0. |
| 5 | Rotation | Specifies the reference rotation in degrees. | [Decimal](../../types/decimal.md) | Yes | See [Decimal](../../types/decimal.md) allowed values. |
| 6 | Description | Specifies the description used to identify the reference instance in the [Drawing Explorer](../../ui/dwg_exp.md). | [Text](../../types/text.md) | No | See [Text](../../types/text.md) allowed values. |
| 7 | Cell | Specifies the address of the cell in the referenced Excel worksheet whose value should be modified. | [Text](../../types/text.md) | No | Microsoft Excel cell address |
| 8 | Value | Specifies the new value to apply to the cell in the referenced Excel worksheet. | [Any](../../types/any.md) | No | See [Any](../../types/any.md) allowed values. |
| ... | Cell | Specifies the address of the cell in the referenced Excel worksheet whose value should be modified. | [Text](../../types/text.md) | No | Microsoft Excel cell address |
| ... | Value | Specifies the new value to apply to the cell in the referenced Excel worksheet. | [Any](../../types/any.md) | No | See [Any](../../types/any.md) allowed values. |

## Example

| Instruction | Param 1 | Param 2 | Param 3 | Param 4 | Param 5 | Param 6 | Param 7 | Param 8 |
|---|---|---|---|---|---|---|---|---|
| ^^DRAWREF | MyRef | 100 | 150 | 2.5 | 90 | MyRefInstance | B12 | New value |

## Notes

- See [Angles](../../definitions/angles.md) for additional information about the `Rotation` parameter.
- `Description` parameter is optional and does not need to be unique. However, defining it is strongly recommended to make the reference instance easier to identify in the Drawing Explorer. If not specified, the reference instance is identified in the Drawing Explorer using the `Reference` parameter.
- All parameters beyond the sixth must define sequential `Cell`/`Value` pairs that will be applied to a temporary copy of the file specified by `Reference`. Any resulting issues will be detected by the Debugger but will not be visible in the original file.

## Minimum version

1.0.6265.0