# nearby-points documentation

### `PointData` abstract class

Represents a point in the database. Extend this class to add additional data.

`.id` - readonly `string` - generated in the `PointData` constructor with `crypto.randomUUID()`

`.x` - readonly `number` - x coordinate

`.y` - readonly `number` - y coordinate


`PointData` and its children classes should be immutable. Please use the `.move()` or `.edit()` functions of `PositionalDB` to change data, so that changes can be reflected in the database.


### `PositionalDB` class

Represents a database filled with points on a 2D plane.


`.db` - `Database` from `better-sqlite3` package

`.blockSize` - readonly `number` - read more [here](#PositionalDB-and-Blocks)

**`new PositionalDB(filename: string, dbvalues: string, blockSize: number = 20)`**

* `filename` - filename of `.db` file

* `dbvalues` - comma separated string representation of fields you want to serialize and their SQL types. These should correspond with fields in the class that extended `PointData`. 
example: `"age INTEGER, height REAL, name TEXT"` matches with a `Person` class with fields `person.age`, `person.height`, `person.name`

* `blockSize` - optionally, set the [block size](#PositionalDB-and-Blocks)


`.add(data)` - Add data to db


`.rem(data)` - Remove data from db

`.rem(id, x?, y?)` - Remove data from db. If x and y are not provided, all [blocks](#PositionalDB-and-Blocks) must be searched 


`.move(data, newX, newY)` - Move specified point to new coordinates. Returns the new data object.

`.moveWithId(id, newX, newY, prevX?, prevY?)` - Same as above but with id and optional `prevX` `prevY` params


`.edit(data, fields)` - Update data by merging it with `fields` object like so: `{...data, ...fields}` Returns the new data object.

`.editWithId(id, fields, x?, y?)` - Same as above but with id and optional `x` `y` params


`.getWithinRadius(x, y, radius)` - Get all points within circular area

`.getWithinRect(x, y, width, height)` - Get all points within rectangular area. `x` and `y` params refer to the upper left corner of desired area.


`.getAll()` - Get all points

`.get(id, x?, y?)` - Get specific point. if x and y are not provided, all [blocks](#PositionalDB-and-Blocks) must be searched 


### PositionalDB and Blocks

`PositionalDB` splits the plane into a grid, and only checks blocks near the radius or rectangle when searching for points.


`.blockSize` denotes the size of these blocks. Customize this value with the `PositionalDB` constructor.


![diagram of grid created by PositionalDB](https://github.com/troylu8/nearby-points/blob/master/resources/positionaldb-blocks.png)


When data is added into an empty block, a SQL table is created for that block.

When the last data point in a block is removed, the corresponding SQL table is dropped.