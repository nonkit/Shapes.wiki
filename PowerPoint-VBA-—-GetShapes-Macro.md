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
## See Also
- [Small Basic: GetShapes VBA: PowerPoint Macro-Enabled Presentation](https://github.com/nonkit/SBResources/tree/master/ppt) (nonkit/Small Basic Resources)
- [ToVBA.sb](https://github.com/nonkit/Shapes/blob/master/ToVBA.sb) (this repo)
## Additional Resources
- [Small Basic: Shapes Converter to PowerPoint VBA](https://social.technet.microsoft.com/wiki/contents/articles/37399.small-basic-shapes-converter-to-powerpoint-vba.aspx) (TechNet Wiki)
____
