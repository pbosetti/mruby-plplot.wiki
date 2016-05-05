# Description
A data frame holding sequences of values organised by columns. Each column has a name. It can be regarded as a table.

## Methods

### `PLPlot::DataFrame.new(*names)`
Creates a new instance with the column names provided as variable-size arguments list.

### `PLPlot::DataFrame#<<(ary)`
Adds a line of values. `ary` must be an Array whose length must be exactly equal to the number of columns.

### `PLPlot::DataFrame#length`
Returns the number of rows in the table.

### `PLPlot::DataFrame#[](column)`
Returns an array of values representing the given column, which can be specified either by index or by name.

