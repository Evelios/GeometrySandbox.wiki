These are the base types of the pen plotter system.

* `Plotter`: Main type which is responsible for holding all the information to draw on the pen plotter
  * The plotter is made up of a canvas and the different drawing layers holding all the paths that are going to be drawn
  * `Canvas`: The page size and margin/padding you are using around the border of the print
  * `Layers`: The path geometries and pen type that is being used to draw each layer of the print
    * `IGeometry`: The base type of all geometries using the [Math.Geometry](https://thomasgwaters.com/Math.Geometry/) library which create the path that the pen will print on the page. These paths are grouped by all the lines that will be drawn within the same pen path. That would be ones that are drawn with the same thickness and pen color
    * `Pen`: The pen contains the thickness and color of the pen that is being drawn to the page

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
