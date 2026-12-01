# Drawing Explorer

Describes the features available in the Drawing Explorer to browse drawing elements and inspect their properties.

## Category

User Interface

## Content

![Drawing Explorer.](rsx/dwg_exp.png)

The Drawing Explorer is organized into three sections:

### Search Box

Allows searching for drawing elements. Selecting a result highlights the corresponding element in the Drawing Tree and, in the case of a Point, also in the [Drawing Window](dwg_win.md).

| Input | Element found |
|---|---|
| Partial name | Sheets or properties |
| Full name | Sheets or properties |
| [Point Path](../definitions/point_path.md) | Related point |
| [Property Path](../definitions/property_path.md) | Related property |

### Drawing Tree

Allows navigating the hierarchy of referenced sheets and their properties. Selecting a node displays its associated information in the Information Box.

### Information Box

Displays information about the selected node in the Drawing Tree.

## Minimum version

1.0.6265.0