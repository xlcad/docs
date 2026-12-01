# Expressions

Defines how expressions can be used to provide values for instruction parameters.

## Category

Definitions

## Content

Expressions allow mathematical operations and dynamic references to be used in any XL CAD instruction parameter, subject to the parameter's expected type and allowed values.
An expression can combine numeric values, Point Paths and Property Paths to calculate a result based on geometric elements and spreadsheet data.

| Element | Description |
|---|---|
| Numeric value | [Integer](../types/integer.md) or [Decimal](../types/decimal.md) value. ¹ |
| [Point Path](point_path.md) | References to geometric points defined by drawing instructions. |
| [Property Path](property_path.md) | References to properties defined in worksheets. |

Expressions support the following mathematical symbols:

|Symbol|Description|
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `( )` | Parentheses for grouping operations and controlling the order of evaluation |

Examples:

| Expression | Description |
|---|---|
| `10 * (5.5 + 2.75)` | Combines numeric values using mathematical operators. |
| `B16.B6 * 2.2` | Uses a Property Path in a mathematical expression. |
| `H19.F4.1.Y + 10.55` | Uses the `Y` coordinate of a referenced point in a mathematical expression. |

Expressions make it possible to establish dynamic relationships between geometric elements and spreadsheet data, allowing drawings to adapt automatically when their underlying values change.

## Notes

- XL CAD gives precedence to expression evaluation whenever a value can be interpreted as a valid expression, even if it is intended to represent a string, such as a date. For example, `2026-11-25` is interpreted as a mathematical expression and evaluated to `1990`. To ensure that such a value is treated as a string, modify it or append a character that prevents it from being interpreted as a valid expression.
- When processing an expression, XL CAD performs the following operations:
  1. Identifies and resolves any Point Paths and Property Paths.
  2. Evaluates the resulting mathematical expression.
  3. Validates the resulting value against the expected type and any applicable parameter constraints.
- If an expression cannot be evaluated, or one or more of its operands cannot be resolved, XL CAD reports an error through the Debugger.
- Point Paths and Property Paths cannot be resolved if used before their owning instructions have been processed. Please refer to the [Instructions processing order](instr_proc_ord.md) rules.
- ¹ When used in an expression, numeric values must use a period `.` as the decimal separator. Thousand separator is not allowed.

## Minimum version

1.0.6265.0
