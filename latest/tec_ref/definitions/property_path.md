# Property Path

Defines how properties belonging to worksheets can be identified and referenced using Property Paths.

## Category

Definitions

## Content

A Property Path identifies a property defined in a worksheet using the [`^^PROP`](../instructions/resources/prop.md) instruction.

Property Paths are derived from the cell addresses of the instructions involved in the drawing process, starting from the root worksheet and following the hierarchy of referenced worksheets until reaching the instruction that defines the property. **Any change to the addresses involved invalidates existing references.**

The cell addresses are separated by periods `.`.

Property Paths can be used in [Expressions](expressions.md) to reference worksheet properties and establish dynamic relationships between spreadsheet data and geometric elements.

Examples:

| Expression | Description |
|---|---|
| `B18.B6` | Retrieves the `Value` of property `B18.B6`. |

The Property Path is displayed in the GENERAL section, together with other property information, when a property node is selected in the [Drawing Explorer](../ui/dwg_exp.md).

![Property Path and other informations in the Drawing Explorer Window.](../ui/rsx/dwg_exp.png)

| Field | Description |
|---|---|
| `Cell` | Identifies the worksheet cell containing the property's value. This address can be used in the optional `Cell` parameters of the [`^^DRAWREF`](../instructions/drawing/drawref.md) instruction. |
| `Value` | Displays the current value of the property. |
| `Formula` | Displays the formula used to calculate the property's value, if defined. |

For information about `Description`, `Scale adjustment` and `Output`, please refer to the [`^^PROP`](../instructions/resources/prop.md) instruction.

## Notes

- Valid Property Paths used in [Expressions](expressions.md) cannot be resolved before their owning instructions have been processed. Refer to the [Instructions processing order](instr_proc_ord.md) rules.

## Minimum version

1.0.6265.0
