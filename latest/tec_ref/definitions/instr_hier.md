# Instructions hierarchy

Defines how instructions defined in parent and referenced worksheets are managed.

## Category

Definitions

## Content

The following instruction categories are managed according to these rules:

1. **Drawing settings**  
Instructions defined in a parent worksheet take precedence over the same instructions defined in referenced worksheets.

2. **Drawing resources**  
Instructions defined in a parent worksheet take precedence over instructions with the same identifier (`Name` parameter) defined in referenced worksheets, except for [`^^REF`](../instructions/resources/ref.md) and [`^^IMG`](../instructions/resources/img.md). These instructions can use the same identifier in different referenced worksheets, including nested references, because each [`^^DRAWREF`](../instructions/drawing/drawref.md) or [`^^DRAWIMG`](../instructions/drawing/drawimg.md) instruction refers to the corresponding definition in the worksheet where the instruction is defined.

## Minimum version

1.0.6265.0
