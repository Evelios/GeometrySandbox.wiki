These are the base types of the pen plotter system.

* `Plotter`: Main type which is responsible for holding all the information to draw on the pen plotter
  * The plotter is made up of a canvas and the different drawing layers holding all the paths that are going to be drawn
  * `Canvas`: The page size and margin/padding you are using around the border of the print
  * `Layers`: The path geometries and pen type that is being used to draw each layer of the print
    * `IGeometry`: The base type of all geometries using the [Math.Geometry](https://thomasgwaters.com/Math.Geometry/) library which create the path that the pen will print on the page. These paths are grouped by all the lines that will be drawn within the same pen path. That would be ones that are drawn with the same thickness and pen color
    * `Pen`: The pen contains the thickness and color of the pen that is being drawn to the page
* `Meters`: The base unit of length used for distance and size units. This comes from the [Math.Units](https://thomasgwaters.com/Math.Units/) package and is the base units used for the _Plotter_ and _Math.Geometry_ libraries.
* `Cartesian`: Coordinate system used in combination with most geometries from the _Math.Geometry_. This is often used in conjunction with the `Meters` unit type
  * Defined as the x axis increasing upwards and y axis increasing to the right. The origin point of this axis is in the center defined by (0, 0)
  * Eg. The type declaration `LineSegment2D<Meters, Cartesian>` is telling us that we have a 2D line segment that is defined by its length in `Meters` with the standard `Cartesian` coordinate system defining our reference frame for the line's endpoints

![Pen Plotter Diagram drawio (3)](https://github.com/Evelios/GeometrySandbox/assets/12739352/c5b24751-c9f7-4edf-b93c-f339ba0400db)

# Rendering

Rendering SVG graphics is done using the [SharpVG](https://github.com/ChrisNikkel/SharpVG) package.

The main function for generating SVG files is the fromPlotter function.

```fsharp
let fromPlotter (plotter: Plotter) : SharpVG.Svg
```

This converts a Plotter object into a [SharpVG.SVG](https://github.com/ChrisNikkel/SharpVG) type that can be rendered on the web, desktop application, or saved to a file.


```fsharp
type Cartesian = Cartesian

type SvgCoordinates = SvgCoordinates

[<RequireQualifiedAccess>]
type Orientation =
    | Portrait
    | Landscape
```
