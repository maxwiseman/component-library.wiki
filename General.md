Components can be customized in multiple ways. By opening the general.css file, you can adjust RGB values for the accent color, hover offset, text color, and font family. The accent color is the default color for all components, and the hover offset is the value by which the accent color should be decreased by when hovering (can be negative).

After creating a component, you can give adjust the components color by changing the color-r, color-g, and color-b variables (alpha is calculated automatically, and cannot be adjusted manually).

For example, you can create a red chip like this using the style attribute:
```
<head>
    <link rel="stylesheet" href="./general.css">
    <link rel="stylesheet" href="./chips.css">
</head>
<div class="chip filled" style="--color-r: 255; --color-g: 0; --color-b: 0;">
    Chip
</chip>
```

Select components such as buttons and chips support certain children, such as an SVG. This allows you to add icons to buttons and chips.