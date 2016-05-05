# Description
The module `PLPlot` can be regarded as a singleton class: it has module methods and also stored properties, so it somehow works as a class instance. All the plot commands shall be wrapped into a block passed to `PLPlot.plot()` function, with a single block parameter that represents the `PLPlot` module itself:

```ruby
PLPlot.plot(output_filename) do |p|
  # p is an alias to PLPlot
end # output file is saved here!
```

## Stored properties
### `PLPlot.scaling` (write-only)
Sets the type of axes scaling: only the values of `:free`, `:equal` (same scale on X and Y), and `:square` (same graphical length of X and Y) are permitted.

**NOTE** Call this within `PLPlot.plot` block, in between each single `p.load` and `p.labels`.

### `PLPlot.box` (write-only)
Selects the desired type of box: possible values are in `PLPlot::BOX_CODES` (`:nothing`, `:box_only`, `:ticks`, `:axes`, `:major`, `:minor`).

**NOTE** Call this within `PLPlot.plot` block, in between each single `p.load` and `p.labels`.

### `PLPlot.colors` (read-only)
Returns the list of available color codes.

### `PLPlot.version` (read-only)
Returns the version of the underlying PLplot library.

### `PLPlot.chr_scale` (read and write)
Represents the current value (sticky!) for scaling the size of glyphs used when doing points charts. Defaults to 1.

## Methods
### `PLPlot#set_grid(nx=1, ny=2)`
Decide how many individual charts to put into a single page in a rectangular grid of `nx` by `ny` elements. If this method is not called, the default is one single chart per page.
**NOTE** This method shall be called *before* `PLPlot.plot`.

### `PLPlot#set_page(width, height)`
Sets the desired size of the output image to `width` x `height` pixels.

**NOTE** This method shall be called *before* `PLPlot.plot`.

### `PLPlot#plot(filename=nil, dev=nil, &block)`
Prepares the plotting. If given, `dev` must be the name of one of the available devices in `PLPlot::FORMATS`. If `dev`is omitted, its value is inferred by the extension of `filename`. If `filename` is also missing, the user is prompted for selecting device and filename.

The `block` must be given, and the block parameter is an alias to `PLPLot` and can be used for compactness within the block.

### `PLPlot#load(ary)`
Move to the next grid position on the page and prepares it for plotting. At the same time, sets the ranges for both axes to hold all the series in `ary`, which must be an Array of [`PLPlot::Series`](plplot_series).

Also, sets the internal variable `@series` to `ary` and prepares for tracking the styles used by the forthcoming plotting commands in order to enable correct representation of a legend.

**NOTE** Call this *within* the `PLPlot.plot` block.


### `PLPlot#set_range(xmin, xmax, ymin, ymax)`
Explicitly selects the ranges for the current chart. It is often used as `p.set_range(*series.range)`.

**NOTE** Call this *within* the `PLPlot.plot` block.


### `PLPlot#envelope(series=nil)`
Returns an array of four elements `[xmin, xmax, ymin, ymax]` representing the envelope for the currently selected series (see `PLPLot#select`) or for a given array of series.

**NOTE** Call this *within* the `PLPlot.plot` block.


### `PLPlot#labels(xlab, ylab, title="")`
Sets the labels for X and Y axes, and optionally for the current chart.

**NOTE** Call this *within* the `PLPlot.plot` block.


### `PLPlot#cycle_color`
At each invocation, returns the next available color code from 0 up to 15. Goes back to 0 on overflow. Useful for plotting large groups of series.

**NOTE** Call this *within* the `PLPlot.plot` block.


### `PLPlot#legend(pos, series=nil)`
Adds a legend box at the given position `pos` for the currently selected series (see `PLPLot#select`) or for a given array of series.

The position key `pos` must be a string made by a combination of the current characters (up to three): o, i, t, b, l, r (meaning outer, inner, top, bottom, left, and right, respectively).

**NOTE** Call this *within* the `PLPlot.plot` block.

