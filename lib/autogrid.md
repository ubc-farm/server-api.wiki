## Modules

<dl>
<dt><a href="#module_lib/autogrid">lib/autogrid</a></dt>
<dd></dd>
</dl>

## Constants

<dl>
<dt><a href="#reader">reader</a> : <code>jsts.io.GeoJSONParser</code></dt>
<dd><p>GeoJSONWriter seems to be broken; just extract the parser and run that
instead. GeoJSONWriter.write just runs parser.write anyways.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#init">init(factory)</a></dt>
<dd><p>Initializes the geometry factory for creating cells. A factory can be
passed before creating grid cell instances so it is used instead.</p>
</dd>
<dt><a href="#build">build()</a> ⇒ <code>Array.&lt;jsts.geom.Coordinate&gt;</code></dt>
<dd><p>Creates a clockwise path from the start
point of the cell.</p>
</dd>
<dt><a href="#weaken">weaken(container)</a> ⇒ <code>jsts.geom.Polygon</code></dt>
<dd><p>Weakens the cell because it partially lies outside the container.
The weak property can be used to get a partial cell that fits properly
as the extra portion is chopped off.</p>
</dd>
<dt><a href="#get">get(index)</a> ⇒ <code>*</code></dt>
<dd><p>If the index does not exist, return the default instead</p>
</dd>
<dt><a href="#equal">equal(one, two)</a> ⇒ <code>boolean</code></dt>
<dd><p>Function used to check equality.
Can be redefined later if needed.</p>
</dd>
<dt><a href="#add">add(value)</a> ⇒ <code>PolygonSet</code></dt>
<dd><p>Equivalent to Set.add(). Adds an element to
the set if it isn&#39;t in there already.</p>
</dd>
<dt><a href="#forceAdd">forceAdd(value)</a> ⇒ <code>PolygonSet</code></dt>
<dd><p>Adds without double-checking that an item isn&#39;t in the set.
Useful if you already checked Set.has() beforehand.</p>
</dd>
<dt><a href="#delete">delete(value)</a> ⇒ <code>boolean</code></dt>
<dd><p>Equivalent to Set.delete(). Removes a value
from the set.</p>
</dd>
<dt><a href="#has">has(value)</a> ⇒ <code>boolean</code></dt>
<dd><p>Equivalent to Set.has(). Checks if a value is
in the set.</p>
</dd>
</dl>

<a name="module_lib/autogrid"></a>

## lib/autogrid
<a name="reader"></a>

## reader : <code>jsts.io.GeoJSONParser</code>
GeoJSONWriter seems to be broken; just extract the parser and run thatinstead. GeoJSONWriter.write just runs parser.write anyways.

**Kind**: global constant  
<a name="init"></a>

## init(factory)
Initializes the geometry factory for creating cells. A factory can bepassed before creating grid cell instances so it is used instead.

**Kind**: global function  

| Param | Type |
| --- | --- |
| factory | <code>jsts.geom.GeometryFactory</code> | 

<a name="build"></a>

## build() ⇒ <code>Array.&lt;jsts.geom.Coordinate&gt;</code>
Creates a clockwise path from the startpoint of the cell.

**Kind**: global function  
<a name="weaken"></a>

## weaken(container) ⇒ <code>jsts.geom.Polygon</code>
Weakens the cell because it partially lies outside the container.The weak property can be used to get a partial cell that fits properlyas the extra portion is chopped off.

**Kind**: global function  
**Returns**: <code>jsts.geom.Polygon</code> - smaller cell  

| Param | Type |
| --- | --- |
| container | <code>jsts.geom.Polygon</code> | 

<a name="get"></a>

## get(index) ⇒ <code>\*</code>
If the index does not exist, return the default instead

**Kind**: global function  
**Returns**: <code>\*</code> - default value  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>\*</code> | key for the map |

<a name="equal"></a>

## equal(one, two) ⇒ <code>boolean</code>
Function used to check equality.Can be redefined later if needed.

**Kind**: global function  
**Returns**: <code>boolean</code> - are they equal?  

| Param | Type |
| --- | --- |
| one | <code>jsts.geom.Geometry</code> | 
| two | <code>jsts.geom.Geometry</code> | 

<a name="add"></a>

## add(value) ⇒ <code>PolygonSet</code>
Equivalent to Set.add(). Adds an element tothe set if it isn't in there already.

**Kind**: global function  
**Returns**: <code>PolygonSet</code> - this set  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>jsts.geom.Geometry</code> | item to add |

<a name="forceAdd"></a>

## forceAdd(value) ⇒ <code>PolygonSet</code>
Adds without double-checking that an item isn't in the set.Useful if you already checked Set.has() beforehand.

**Kind**: global function  
**Returns**: <code>PolygonSet</code> - this set  
**Throws**:

- if value isn't a jsts geometry - specifically if it doesn't have the equalsExact function as a property


| Param | Type | Description |
| --- | --- | --- |
| value | <code>jsts.geom.Geometry</code> | item to add |

<a name="delete"></a>

## delete(value) ⇒ <code>boolean</code>
Equivalent to Set.delete(). Removes a valuefrom the set.

**Kind**: global function  
**Returns**: <code>boolean</code> - true if the item was deleted and in the set  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>jsts.geom.Geometry</code> | item to delete |

<a name="has"></a>

## has(value) ⇒ <code>boolean</code>
Equivalent to Set.has(). Checks if a value isin the set.

**Kind**: global function  
**Returns**: <code>boolean</code> - value in the set?  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>jsts.geom.Geometry</code> | item to check |

