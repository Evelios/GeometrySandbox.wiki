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