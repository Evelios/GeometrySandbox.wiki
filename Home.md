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

# Canvas

The `Canvas` is the piece of paper that you want to draw or render the generative artwork to. When drawing on the page, we generally want to leave a margin on the edge of the page from what we are drawing. Setting a buffer of about 1 inch around the edge of the page gives some wiggle room for the plotter and us in setup as well as giving the artwork

When working with the `Canvas` object, we have several important distinctions of where you are placing geometry on the canvas. To make it easier to work with when designing something new to draw. This can but removed as well if desired. In order to not have to keep track of this inset starting point, the margin for the page is set at the bottom left hand corner of the workable area. The workable area is the area within the page that doesn't include the outer margin. This allows us to work within entirely positive numbers in the normal cartesian (x-up, y-right) coordinate system. The distinction between the `Canvas.height` and the `Canvas.workingHeight` here is important. This allows us to dynamically work within only the area of the page that we are going to be drawing on.

> Note: Drawing within the margin and outside of the page is not enforced! Geometries outside this area will still be added to the SVG image

![Canvas Dimensions](https://github.com/Evelios/GeometrySandbox/assets/12739352/3c77ff5e-e640-47a3-a95a-4aaa39061405)


# Coordinate Systems

When drawing the elements on the canvas, it's important to think about the coordinate systems that are being used. Mathematically, we've been trained to think about the cartesian coordinate system where the y-axis goes from negative on the bottom and positive up top and the x-axis going from negative on the left and positive on the right. However, when working with Pixels, and when drawing on the screen, the y-axis is flipped. The origin point is also something that needs to be taken into account. For the cartesian system, you can choose where the origin is. Should it be in the center of the paper, or at the bottom left hand corner of the page so that all your values are positive? This is your decision to make, but when drawing the pixels on the screen, the origin is located at the top left corner of the screen. Therefore, with the origin at the top left, the x-axis increases to the right, and the y-axis increases as you go down the screen.

Since it is easier to reason about things once you have a well defined coordinate system, it is important to define this translation and make sure to separate those two contexts. I find it easier to think in the cartesian space, and given that the size of the paper is also using the units of Meters instead of Pixels, we might as well make the full distinction between the two.

```fsharp
// Coordinate system used for the geometry generation
type Cartesian = Cartesian
// Coordinate system used for drawing to the screen
type YAxisDown = YAxisDown

// The important conversion of units and coordinate system to make our drawing renderable
type CoordinateConversion = Drawing<Meters, Cartesian> -> Drawing<Pixels, YAxisDown>
```

# Creating A Plotter with Paths

Boiling down a pen plotter print to the basics, we have some paths that we want to draw with a handful of different pens to a piece of paper. The first thing we can do after importing our library is to set up our canvas. Let's create an A4 page rotated in the Landscape orientation, and containing a 1 inch margin around the outside.

```fsharp
open Plotter

let canvas = 
  Canvas.A4 Orientation.Landscape  // 8.3in wide by 11.7in height
  |> Canvas.withMargin Length.inch
```

If we want to reference things based on the page size we can get the working height and width.
> Remember, the working height and working width are the sizes of the page excluding the margin

```fsharp
let height = Canvas.workingHeight canvas  // 8.3in - 1in = 7.3in
let width = Canvas.workingWidth canvas    // 11.7in - 1in = 10.7in
```

Every drawing is done with some sort of pen. This can be anything that you can put in your pen-plotter, but for all of them, the API is the same.

```fsharp
open Math.Units

let red = 
    Pen.create [
        Pen.thickness (Length.millimeters 0.5)
        Pen.color "#FF0000" ]
    
let green = 
    Pen.create [
        Pen.thickness (Length.millimeters 0.7)
        Pen.color "#00FF00" ]

let blue = 
    Pen.create [
        Pen.thickness (Length.millimeters 0.3)
        Pen.color "#0000FF" ]
```

We then need to create the geometries that we want to draw to the canvas. I'm doing my shapes so that they are drawn in relation to the canvas width and height. If you are always going to use the fixed size canvas, you can use specific
measurements for example if that process is easier for you.

```fsharp
open Math.Geometry

let circle = 
    Circle2D.withRadius (height/4) (Point2D.xy (width/3) (height/3))
    
let square =
    BoundingBox2D.from 
        (Point2D.xy (width/2) (height/2))
        (Point2D.xy (width*2/3) (height*2/3))
        
/// TODO: Fix this one        
let triangle = 
    Triangle2D.from
        (Point2D.xy (width/2) (height/2))
        (Point2D.xy (width/2) (height/2))
        (Point2D.xy (width*2/3) (height*2/3))
Once we have our canvas, pens, and geometries, then we can put them all together.

let plotter = 
    Plotter.create [
        Layer.withPen red [ Plotter.circle circle ]
        Layer.withPen green [ Plotter.boundingBox square ]
        Layer.withPen blue [ Plotter.triangle triangle ]
    ]
```

# Coordinate Systems

When drawing the elements on the canvas, it's important to think about the coordinate systems that are being used. Mathematically, we've been trained to think about the cartesian coordinate system where the y-axis goes from negative on the bottom and positive up top and the x-axis going from negative on the left and positive on the right. However, when working with Pixels, and when drawing on the screen, the y-axis is flipped. The origin point is also something that needs to be taken into account. For the cartesian system, you can choose where the origin is. Should it be in the center of the paper, or at the bottom left hand corner of the page so that all your values are positive? This is your decision to make, but when drawing the pixels on the screen, the origin is located at the top left corner of the screen. Therefore, with the origin at the top left, the x-axis increases to the right, and the y-axis increases as you go down the screen.

Since it is easier to reason about things once you have a well defined coordinate system, it is important to define this translation and make sure to separate those two contexts. I find it easier to think in the cartesian space, and given that the size of the paper is also using the units of Meters instead of Pixels, we might as well make the full distinction between the two.

```fsharp
// Coordinate system used for the geometry generation
type Cartesian = Cartesian
// Coordinate system used for drawing to the screen
type YAxisDown = YAxisDown

// The important conversion of units and coordinate system to make our drawing renderable
type CoordinateConversion = Drawing<Meters, Cartesian> -> Drawing<Pixels, YAxisDown>
```

# Rendering A Pen Plotter

Rendering SVG graphics is done using the [SharpVG](https://github.com/ChrisNikkel/SharpVG) package.

The main function for generating SVG files is the fromPlotter function.

```fsharp
let fromPlotter (plotter: Plotter) : SharpVG.Svg
```

This converts a Plotter object into a [SharpVG.SVG](https://github.com/ChrisNikkel/SharpVG) type that can be rendered on the web, desktop application, or saved to a file.


The starting point of all the drawings is the canvas. From the canvas, we can then reference the height and width which will help us to place our shapes on the page.
