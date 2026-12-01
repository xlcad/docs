# Release notes

## News

1. Added [`^^PROP`](tec_ref/instructions/resources/prop.md) instruction to define worksheet properties and make the associated information available to XL CAD features.
2. Added [`^^POINT`](tec_ref/instructions/drawing/point.md) drawing instruction.
3. Added support for using [Expressions](tec_ref/definitions/expressions.md) in instruction parameters.
4. Added the [Drawing Explorer](tec_ref/ui/dwg_exp.md) window to browse the drawing structure, including referenced worksheets and their properties.

## Issues Fixed

1. Fixed issues in the graphics engine that prevented images and text from being rotated in referenced drawings.
2. Fixed an issue in the graphics engine that caused rendering to stall under certain text conditions.

## Improvements

1. Improved reference handling to allow the same identifier to be used in different [`^^REF`](tec_ref/instructions/resources/ref.md) instructions across different referenced worksheets.
2. Added the `Description` parameter to the [`^^DRAWREF`](tec_ref/instructions/drawing/drawref.md) instruction to make reference instances easier to identify in the [Drawing Explorer](tec_ref/ui/dwg_exp.md).
3. Improved loading performance for drawings with a large number of referenced worksheets, including nested references.

## Documentation Updates

1. Updated the **Notes** section of the [`^^DRAWREF`](tec_ref/instructions/drawing/drawref.md) instruction page.
2. Updated the **Allowed values** section of the `Name` parameter in the [`^^REF`](tec_ref/instructions/resources/ref.md) instruction page.
3. Added a **Notes** section to the [Text](tec_ref/types/text.md) and [Any](tec_ref/types/any.md) type page.
4. Added the [User Interface](tec_ref/ui/README.md) documentation section.