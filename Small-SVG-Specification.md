# Small SVG Specification

## Version 0.41 (DRAFT)

May 19, 2019
Nonki Takahashi

# Overview

Small SVG is defined to save Shapes graphics created with Small Basic program language into a local file. And Small SVG is a subset of SVG (Scalable Vector Graphics). Small SVG supports only following 9 elements.

- SVG element
- Defines element
- Grouping element
- Use element
- Rectangle element
- Ellipse element
- Polygon element (only for isosceles triangle)
- Line element
- Text element

# SVG Element

SVG element has two attributes width and height.
```
<svg width="598" height="428">
  <rect width="300" height="100"
    style="fill:#0000ff;stroke-width:3;stroke:#000000" />
</svg>
```
![](https://github.com/nonkit/Shapes/wiki/Small%20SVG%20Specification%200.3_svg300.png)

# Defines, Grouping, Use Elements

Defines - the 'defs' element defines shapes to reuse.   Grouping - the 'g' element make all shapes in one group "g1".  Use - the 'use' element uses the defined group "g1" to determine the position of the shapes group.
```
<svg width="598" height="428">
  <defs>
    <g id="g1">
      <rect x="0" y= "0" width="300" height="100"
        style="fill:#0000ff;stroke-width:3;stroke:#000000" />
    </g>
  </defs>
  <use x="10" y="10" xlink:href="#g1" />
</svg>
```
![](https://github.com/nonkit/Shapes/wiki/Small%20SVG%20Specification%200.3_grouping300.png)

# Rectangle Element

Rectangle element has six attributes x, y, width, height, style and transform. And the style attributes has three properties fill (color), stroke-width and stroke (color). Color format is #rgb, #rrggbb or color names. Transform attributes has one style rotate(a cx cy). A is the rotation angle. A point (cx, cy) is the rotation center.
```
<svg width="598" height="428">
  <ellipse cx="200" cy="80" rx="100" ry="50"
    style="fill:yellow;stroke:purple;stroke-width:2" 
    transform="rotate(5 200 80)" />
</svg>
```
![](https://github.com/nonkit/Shapes/wiki/Small%20SVG%20Specification%200.3_rect300.png)

# Ellipse Element

Ellipse element has six attributes cx, cy, rx, ry, style and transform. And the style attributes has three properties fill (color), stroke-width and stroke (color). Color format is #rgb, #rrggbb or color names. Transform attributes has one style rotate(a cx cy). A is the rotation angle. A point (cx, cy) is the rotation center.
```
<svg width="598" height="428">
  <ellipse cx="200" cy="80" rx="100" ry="50"
    style="fill:yellow;stroke:purple;stroke-width:2" 
    transform="rotate(5 200 80)" />
</svg>
```
![](https://github.com/nonkit/Shapes/wiki/Small%20SVG%20Specification%200.3_ellipse300.png)

# Polygon Element

Polygon element has three attributes points, style and transform. Points attributes has three points which shapes an isosceles triangle. And the style attributes has three properties fill (color), stroke-width and stroke (color). Color format is #rgb, #rrggbb or color names. Transform attributes has one style rotate(a cx cy). A is angle. A point (cx, cy) is rotation center in the isosceles triangle.
```
<svg width="598" height="428">
  <polygon points="100,210 150,10 200,210" 
    style="fill:lime;stroke:purple;stroke-width:1"
    transform="rotate(30 150 110)" />
</svg>
```
![](https://github.com/nonkit/Shapes/wiki/Small%20SVG%20Specification%200.3_polygon300.png)

# Line Element

Line element has five attributes x1, y1, x2, y2, and style. And the style attributes has two properties stroke-width and stroke (color). Color format is #rgb, #rrggbb or color names. Transform attributes has one style rotate(a cx cy). A is the rotation angle {"[degree](degree)"}. A point (cx, cy) is the rotation center. 
```
<svg width="598" height="428">
  <line x1="100" y1="100" x2="200" y2="200" 
    style="stroke:#ff0000;stroke-width:2"
    transform="rotate(5 150 150)" />
</svg>
```
![](https://github.com/nonkit/Shapes/wiki/Small%20SVG%20Specification%200.3_line300.png)

# Text Element

Text element has five attributes.  X attribute is the left co-ordinate of the text.  Y attribute is the base line co-ordinate of the text (**not the top** co-ordinate).  Fill attribute is the text color.  Font-family attribute is the family name of the font.  Font-size attribute is the font height {"[px](px)"}.
```
<svg width="598" height="428">
  <text x="10" y="65" fill="#ffa500"
    font-family="Verdana"
    font-size="55">Hello, Small Basic!</text>
</svg>
```
![](https://github.com/nonkit/Shapes/wiki/Small%20SVG%20Specification%200.3_text300.png)

# Reference
- [Scalable Vector Graphics (SVG) 1.1 (Second Edition)](http://www.w3.org/TR/SVG/Overview.html)
- [w3schools.com SVG Tutorial](http://www.w3schools.com/svg/default.asp)
- [MDN SVG](https://developer.mozilla.org/en-US/docs/Web/SVG)
____
Copyright (c) 2016-2019 Nonki Takahashi.

[![Creative Commons License](https://i.creativecommons.org/l/by/4.0/88x31.png)](http://creativecommons.org/licenses/by/4.0/)

This work is licensed under a [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/).