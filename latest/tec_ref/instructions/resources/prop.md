# ^^PROP

Defines a worksheet property, making the associated information available to XL CAD features.

## Category

Drawing resources

## Parameters

| Ordinal | Name | Description | Type | Required | Allowed values |
|---|---|---|---|---|---|
| 1 | Name | Specifies the property identifier. | [Text](../../types/text.md) | Yes | See [Text](../../types/text.md) allowed values. |
| 2 | Value | Specifies the property value. | [Any](../../types/any.md) | Yes | See [Any](../../types/any.md) allowed values. |
| 3 | Description | Specifies the property description. | [Text](../../types/text.md) | No | See [Text](../../types/text.md) allowed values. |
| 4 | Scale adjustment | Specifies whether the property value, if numeric, should be adjusted to the scale factor applied when the worksheet is reused as a reference through [`^^DRAWREF`](../drawing/drawref.md). | [Boolean](../../types/boolean.md) | No | See [Boolean](../../types/boolean.md) allowed values. |
| 5 | Output | Specifies whether this property should be made available to output procedures. | [Boolean](../../types/boolean.md) | No | See [Boolean](../../types/boolean.md) allowed values. |

## Example

| Instruction | Param 1 | Param 2 | Param 3 | Param 4 | Param 5 |
|---|---|---|---|---|---|
| ^^PROP | MyProp | 123 | Property Description | 0 | 1 |

## Notes

- This instruction is subject to the rules of the [Instructions Hierarchy](../../definitions/instr_hier.md).
- When `Scale adjustment` is set to `Yes`, the scale factor applied to the property's numeric value is calculated as the product of all scale factors applied by the `^^DRAWREF` instructions along the reference hierarchy, starting from the root worksheet and ending at the worksheet containing the property.
- The `Output` parameter is reserved for future functionality and currently has no effect on XL CAD's available features.

## Minimum version

1.0.6265.0