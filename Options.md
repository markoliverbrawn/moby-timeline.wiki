# Data Structures
## Timeline Options
* **colorMode**: (str) `rainbow|random`
* **colors** (optional): (hex) `[000000, ..., ffffff]`
* **loadFunction** (optional): `(function) customLoader`
* **startDate** (optional): `(date) date`
* **timescales**: [`(timescale) ts1, ts2, ...]`
* **data** (optional):`[(event) event, (event) event, ...]`
* **src** (optional):`[(str|dataSource) url1, (str|dataSource) url2, ...]`

## Event Object
* **date**: `(dateRange) dateRange`
* **title**: `(str) title`
* **image** (optional): `(str) src`
* **description**: `(str) description`
* **link** (optional): `(str) url`
* **keyEvent** (optional): `(bool) true|false`

## Date Object
* **year**: `(int) y`
* **month** (optional): `(int) 1-12`
* **day** (optional): `(int) 1-30`

## Date Range Object
* **start**: `(date|long) d1`
* **end** (optional): `(date|long) d2`

## DataSource Object
* **loadFunction**: `(function) customLoader`
* **url**: `(str) url`

## Timescale Object
* **start**: `(date|long) date`,
* **end** (optional): `(date|long) date`,
* **width**: `(int) width-pixels`
* **interval**:`[(str) val1, (str) val2, ...]`

## Examples
* [Simple Example](https://github.com/markoliverbrawn/moby-timeline/blob/master/examples/example-01.html)
* [Full Example](https://github.com/markoliverbrawn/moby-timeline/blob/master/examples/example-02.html)