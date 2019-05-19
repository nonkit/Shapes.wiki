# PowerPoint VBA - GetShapes Macro

Following code is a sample of GetShapes macro for PowerPoint VBA.  This macro convert shapes in a PowerPoint slide to shape array for Shapes in Small Basic.

## How To Use
- Create blank presentation with PowerPoint.
- [VIEW] [Macros], enter GetShapes in [Macro name], [Create] and replace code listed below.
- Remove shapes and text (except left top rectangle sized 21.1 cm x15.1 cm) if exists.
- Draw picture with shapes (and textboxes).
- [VIEW] [Macros] [GetShapes] [Run] for each slide.
- Copy generated code in subroutine Shapes_init a sample program [SJG122](http://smallbasic.com/program/?SJG122). 
- Modify iMax to the number of elements of shape array in SJG122.
- [Run]
## Supported Shapes
- Rectangle, Oval, Isosceles Triangle, Line, Trapezoid, Hexagon, TextBox
## Known Issues
- Supported only symmetrical shapes (to flip in Small Basic keeping the shapes).
- Group is not supported.  So ungroup before running this macro.
- Border in trapezoid or hexagon may runs off.
- Trapezoid and hexagon are not supported Shapes editor yet.
## Source Code
- [GetShapes.bas](https://gist.github.com/nonkit/24e43173792f9ebe134f789ed07cffbe) (GitHub Gist)
## Other Resources
- [Small Basic: GetShapes VBA: PowerPoint Macro-Enabled Presentation](http://gallery.technet.microsoft.com/Small-Basic-GetShapes-VBA-f8272e03) (TechNet Gallery)
____
Copyright (c) 2015-2019 Nonki Takahashi.

[![Creative Commons License](https://i.creativecommons.org/l/by/4.0/88x31.png)](http://creativecommons.org/licenses/by/4.0/)

This work is licensed under a [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/).
