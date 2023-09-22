Rendering SVG graphics is done using the [SharpVG](https://github.com/ChrisNikkel/SharpVG) package.

The main function for generating SVG files is the `fromPlotter` function.

```fsharp
let fromPlotter (plotter: Plotter) : SharpVG.Svg
```

This converts a Plotter object into a SharpVG.SVG type that can be rendered on the web, desktop application, or saved to a file.