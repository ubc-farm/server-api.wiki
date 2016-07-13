<a name="module_lib/autogrid"></a>

## lib/autogrid

* [lib/autogrid](#module_lib/autogrid)
    * [~PolygonSet](#module_lib/autogrid..PolygonSet) ⇐ <code>Set</code>
        * _instance_
            * [.add(value)](#module_lib/autogrid..PolygonSet+add) ⇒ <code>PolygonSet</code>
            * [.forceAdd(value)](#module_lib/autogrid..PolygonSet+forceAdd) ⇒ <code>PolygonSet</code>
            * [.delete(value)](#module_lib/autogrid..PolygonSet+delete) ⇒ <code>boolean</code>
            * [.has(value)](#module_lib/autogrid..PolygonSet+has) ⇒ <code>boolean</code>
        * _static_
            * [.equal(one, two)](#module_lib/autogrid..PolygonSet.equal) ⇒ <code>boolean</code>
    * [~AutoGridCell](#module_lib/autogrid..AutoGridCell) ⇐ <code>jsts.geom.Polygon</code>
        * [new AutoGridCell(start, width, height, angle)](#new_module_lib/autogrid..AutoGridCell_new)
        * _instance_
            * [.weaken(container)](#module_lib/autogrid..AutoGridCell+weaken) ⇒ <code>jsts.geom.Polygon</code>
        * _static_
            * [.init(factory)](#module_lib/autogrid..AutoGridCell.init)
            * [.build()](#module_lib/autogrid..AutoGridCell.build) ⇒ <code>Array.&lt;jsts.geom.Coordinate&gt;</code>
    * [~DefaultMap](#module_lib/autogrid..DefaultMap) ⇐ <code>Map</code>
        * [new DefaultMap(base, iterable)](#new_module_lib/autogrid..DefaultMap_new)
        * [.get(index)](#module_lib/autogrid..DefaultMap+get) ⇒ <code>\*</code>
    * [~EARTH_RADIUS](#module_lib/autogrid..EARTH_RADIUS) : <code>number</code>
    * [~toDegrees()](#module_lib/autogrid..toDegrees)
    * [~convert(like, [Class])](#module_lib/autogrid..convert) ⇒ <code>LatLng</code>
    * [~equals(one, two)](#module_lib/autogrid..equals) ⇒ <code>boolean</code>
    * [~computeOffset(from, distance, heading, [radius])](#module_lib/autogrid..computeOffset) ⇒ <code>LatLng</code>
    * [~AutoGrid(container, [baseDimensions], [angle])](#module_lib/autogrid..AutoGrid) ⇒ <code>Generator</code>
    * [~merge(factory)](#module_lib/autogrid..merge) ⇒ <code>Generator</code>

<a name="module_lib/autogrid..PolygonSet"></a>

### lib/autogrid~PolygonSet ⇐ <code>Set</code>
Equivalent to set, but with different equalitychecks so similar GridCells are checked properly.

**Kind**: inner class of <code>[lib/autogrid](#module_lib/autogrid)</code>  
**Extends:** <code>Set</code>  

* [~PolygonSet](#module_lib/autogrid..PolygonSet) ⇐ <code>Set</code>
    * _instance_
        * [.add(value)](#module_lib/autogrid..PolygonSet+add) ⇒ <code>PolygonSet</code>
        * [.forceAdd(value)](#module_lib/autogrid..PolygonSet+forceAdd) ⇒ <code>PolygonSet</code>
        * [.delete(value)](#module_lib/autogrid..PolygonSet+delete) ⇒ <code>boolean</code>
        * [.has(value)](#module_lib/autogrid..PolygonSet+has) ⇒ <code>boolean</code>
    * _static_
        * [.equal(one, two)](#module_lib/autogrid..PolygonSet.equal) ⇒ <code>boolean</code>

<a name="module_lib/autogrid..PolygonSet+add"></a>

#### polygonSet.add(value) ⇒ <code>PolygonSet</code>
Equivalent to Set.add(). Adds an element tothe set if it isn't in there already.

**Kind**: instance method of <code>[PolygonSet](#module_lib/autogrid..PolygonSet)</code>  
**Returns**: <code>PolygonSet</code> - this set  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>jsts.geom.Geometry</code> | item to add |

<a name="module_lib/autogrid..PolygonSet+forceAdd"></a>

#### polygonSet.forceAdd(value) ⇒ <code>PolygonSet</code>
Adds without double-checking that an item isn't in the set.Useful if you already checked Set.has() beforehand.

**Kind**: instance method of <code>[PolygonSet](#module_lib/autogrid..PolygonSet)</code>  
**Returns**: <code>PolygonSet</code> - this set  
**Throws**:

- if value isn't a jsts geometry - specifically if it doesn't have the equalsExact function as a property


| Param | Type | Description |
| --- | --- | --- |
| value | <code>jsts.geom.Geometry</code> | item to add |

<a name="module_lib/autogrid..PolygonSet+delete"></a>

#### polygonSet.delete(value) ⇒ <code>boolean</code>
Equivalent to Set.delete(). Removes a valuefrom the set.

**Kind**: instance method of <code>[PolygonSet](#module_lib/autogrid..PolygonSet)</code>  
**Returns**: <code>boolean</code> - true if the item was deleted and in the set  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>jsts.geom.Geometry</code> | item to delete |

<a name="module_lib/autogrid..PolygonSet+has"></a>

#### polygonSet.has(value) ⇒ <code>boolean</code>
Equivalent to Set.has(). Checks if a value isin the set.

**Kind**: instance method of <code>[PolygonSet](#module_lib/autogrid..PolygonSet)</code>  
**Returns**: <code>boolean</code> - value in the set?  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>jsts.geom.Geometry</code> | item to check |

<a name="module_lib/autogrid..PolygonSet.equal"></a>

#### PolygonSet.equal(one, two) ⇒ <code>boolean</code>
Function used to check equality.Can be redefined later if needed.

**Kind**: static method of <code>[PolygonSet](#module_lib/autogrid..PolygonSet)</code>  
**Returns**: <code>boolean</code> - are they equal?  

| Param | Type |
| --- | --- |
| one | <code>jsts.geom.Geometry</code> | 
| two | <code>jsts.geom.Geometry</code> | 

<a name="module_lib/autogrid..AutoGridCell"></a>

### lib/autogrid~AutoGridCell ⇐ <code>jsts.geom.Polygon</code>
Self-building cell of an AutoGridCreates a path from the given starting point and dimensions

**Kind**: inner class of <code>[lib/autogrid](#module_lib/autogrid)</code>  
**Extends:** <code>jsts.geom.Polygon</code>  

* [~AutoGridCell](#module_lib/autogrid..AutoGridCell) ⇐ <code>jsts.geom.Polygon</code>
    * [new AutoGridCell(start, width, height, angle)](#new_module_lib/autogrid..AutoGridCell_new)
    * _instance_
        * [.weaken(container)](#module_lib/autogrid..AutoGridCell+weaken) ⇒ <code>jsts.geom.Polygon</code>
    * _static_
        * [.init(factory)](#module_lib/autogrid..AutoGridCell.init)
        * [.build()](#module_lib/autogrid..AutoGridCell.build) ⇒ <code>Array.&lt;jsts.geom.Coordinate&gt;</code>

<a name="new_module_lib/autogrid..AutoGridCell_new"></a>

#### new AutoGridCell(start, width, height, angle)

| Param | Type | Description |
| --- | --- | --- |
| start | <code>jsts.geom.Coordinate</code> |  |
| width | <code>number</code> | of cell |
| height | <code>number</code> | of cell |
| angle | <code>number</code> | of baseline, in degrees |

<a name="module_lib/autogrid..AutoGridCell+weaken"></a>

#### autoGridCell.weaken(container) ⇒ <code>jsts.geom.Polygon</code>
Weakens the cell because it partially lies outside the container.The weak property can be used to get a partial cell that fits properlyas the extra portion is chopped off.

**Kind**: instance method of <code>[AutoGridCell](#module_lib/autogrid..AutoGridCell)</code>  
**Returns**: <code>jsts.geom.Polygon</code> - smaller cell  

| Param | Type |
| --- | --- |
| container | <code>jsts.geom.Polygon</code> | 

<a name="module_lib/autogrid..AutoGridCell.init"></a>

#### AutoGridCell.init(factory)
Initializes the geometry factory for creating cells. A factory can bepassed before creating grid cell instances so it is used instead.

**Kind**: static method of <code>[AutoGridCell](#module_lib/autogrid..AutoGridCell)</code>  

| Param | Type |
| --- | --- |
| factory | <code>jsts.geom.GeometryFactory</code> | 

<a name="module_lib/autogrid..AutoGridCell.build"></a>

#### AutoGridCell.build() ⇒ <code>Array.&lt;jsts.geom.Coordinate&gt;</code>
Creates a clockwise path from the startpoint of the cell.

**Kind**: static method of <code>[AutoGridCell](#module_lib/autogrid..AutoGridCell)</code>  
<a name="module_lib/autogrid..DefaultMap"></a>

### lib/autogrid~DefaultMap ⇐ <code>Map</code>
A map with a default value

**Kind**: inner class of <code>[lib/autogrid](#module_lib/autogrid)</code>  
**Extends:** <code>Map</code>  

* [~DefaultMap](#module_lib/autogrid..DefaultMap) ⇐ <code>Map</code>
    * [new DefaultMap(base, iterable)](#new_module_lib/autogrid..DefaultMap_new)
    * [.get(index)](#module_lib/autogrid..DefaultMap+get) ⇒ <code>\*</code>

<a name="new_module_lib/autogrid..DefaultMap_new"></a>

#### new DefaultMap(base, iterable)

| Param | Type | Description |
| --- | --- | --- |
| base | <code>\*</code> | the default value for this map |
| iterable | <code>Iterable.&lt;K, V&gt;</code> | passed to Map constructor |

<a name="module_lib/autogrid..DefaultMap+get"></a>

#### defaultMap.get(index) ⇒ <code>\*</code>
If the index does not exist, return the default instead

**Kind**: instance method of <code>[DefaultMap](#module_lib/autogrid..DefaultMap)</code>  
**Returns**: <code>\*</code> - default value  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>\*</code> | key for the map |

<a name="module_lib/autogrid..EARTH_RADIUS"></a>

### lib/autogrid~EARTH_RADIUS : <code>number</code>
Earth's radius (at the Ecuator) of 6378137 meters.

**Kind**: inner constant of <code>[lib/autogrid](#module_lib/autogrid)</code>  
<a name="module_lib/autogrid..toDegrees"></a>

### lib/autogrid~toDegrees()
Replaces jsts.algorithm.Angle since it seems to be missing right now.Utility functions for working with angles. Unless otherwise noted, methods in this class express angles in radians.

**Kind**: inner method of <code>[lib/autogrid](#module_lib/autogrid)</code>  
**See**: http://bjornharrtell.github.io/jsts/doc/api/jsts.algorithm.Angle.html  
<a name="module_lib/autogrid..convert"></a>

### lib/autogrid~convert(like, [Class]) ⇒ <code>LatLng</code>
Converts an object into a LatLng. Tries a few different methods:1. If instanceof LatLng, clone and return the object2. If it has 'lat' and 'lng' properties...   2a. if the properties are functions (like Google LatLngs),        use the lat() and lng() values as lat and lng   2b. otherwise get lat and lng, parse them as floats and try them3. If it has 'lat' and *'long'* properties,   parse them as floats and return a LatLng4. If it has number values for 0 and 1, use 1 as latitude and 0   as longitude.5. If it has x and y properties, try using y as latitude and x and    longitude.

**Kind**: inner method of <code>[lib/autogrid](#module_lib/autogrid)</code>  

| Param | Type | Default |
| --- | --- | --- |
| like | <code>any</code> |  | 
| [Class] | <code>function</code> | <code>LatLng</code> | 

<a name="module_lib/autogrid..equals"></a>

### lib/autogrid~equals(one, two) ⇒ <code>boolean</code>
Comparison function

**Kind**: inner method of <code>[lib/autogrid](#module_lib/autogrid)</code>  

| Param | Type |
| --- | --- |
| one | <code>LatLng</code> | 
| two | <code>LatLng</code> | 

<a name="module_lib/autogrid..computeOffset"></a>

### lib/autogrid~computeOffset(from, distance, heading, [radius]) ⇒ <code>LatLng</code>
Returns the LatLng resulting from moving a distance from an origin in the specified heading (expressed in degrees clockwise from north).

**Kind**: inner method of <code>[lib/autogrid](#module_lib/autogrid)</code>  

| Param | Type |
| --- | --- |
| from | <code>LatLng</code> | 
| distance | <code>number</code> | 
| heading | <code>number</code> | 
| [radius] | <code>number</code> | 

<a name="module_lib/autogrid..AutoGrid"></a>

### lib/autogrid~AutoGrid(container, [baseDimensions], [angle]) ⇒ <code>Generator</code>
Using flood-fill algorithm, fill the container with grid rectangles.

**Kind**: inner method of <code>[lib/autogrid](#module_lib/autogrid)</code>  
**Throws**:

- if container isn't a jsts geometry

**Yields**: <code>jsts.geom.Polygon</code> grid cell  

| Param | Type | Description |
| --- | --- | --- |
| container | <code>jsts.geom.Polygon</code> | polygon to fill with grid |
| [baseDimensions] | <code>Object</code> |  |
| [baseDimensions.width] | <code>number</code> | width of each cell |
| [baseDimensions.height] | <code>number</code> | height of each cell |
| [angle] | <code>number</code> | of the grid |

<a name="module_lib/autogrid..merge"></a>

### lib/autogrid~merge(factory) ⇒ <code>Generator</code>
Coroutine function that wraps union from JSTS. Each value passed to the generator is united with the previous result.

**Kind**: inner method of <code>[lib/autogrid](#module_lib/autogrid)</code>  
**Yields**: <code>Geometry</code> the complete geometry  

| Param | Type | Description |
| --- | --- | --- |
| factory | <code>GeometryFactory</code> | to build blank geometry with |

