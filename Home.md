# Concepts

PLPlot class (unless the original PLplot library, which is pure C/Fortran!) relies on the separation of data (several sequences of numbers), series (graphical representation of an individual sequence on a chart), and plot (the whole graphical image).

Data are represented by instances of the `PLPlot::DataFrame` class. Series are represented by instances of the `PLPlot::Series` class, which on creation are linked to a given `DataFrame`. Finally, `PLPlot` itself is a module that behaves like a singleton class and that is used to create a graphical representation of one or more series into one or more charts (i.e. cartesian axes).

A typical usage is given in the `README.md`, where a `PLPlot::DataFrame` instance is created with three columns and then filled up with 100 triplets of numbers (time, sine, and cosine). Then two series are created and linked to the data frame. The first series selects the first two columns, and the second series selects the first and the third one (by names, of course). Finally, we set the size and the number of charts we want and then we fill up each charts either with points or lines (or both) representations of the two series.

# Classes description

* [`PLPlot`](plplot)
* [`PLPlot::DataFrame`](plplot_dataframe)
* [`PLPlot::Series`](_plplot_series)