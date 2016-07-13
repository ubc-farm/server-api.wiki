<a name="module_lib/geojson"></a>

## lib/geojson

* [lib/geojson](#module_lib/geojson)
    * [.Feature](#module_lib/geojson.Feature)
        * [new Feature(geometry, properties, [id])](#new_module_lib/geojson.Feature_new)
        * [.toJSON()](#module_lib/geojson.Feature+toJSON) ⇒ <code>Object</code>
    * [.FeatureCollection](#module_lib/geojson.FeatureCollection) ⇐ <code>Array</code>
        * [new FeatureCollection(features)](#new_module_lib/geojson.FeatureCollection_new)
        * [.features](#module_lib/geojson.FeatureCollection+features) : <code>Array.&lt;Feature&gt;</code>
        * [.toJSON()](#module_lib/geojson.FeatureCollection+toJSON) ⇒ <code>Object</code>
    * [.Position](#module_lib/geojson.Position)
        * [new Position(value, value[)](#new_module_lib/geojson.Position_new)
        * _instance_
            * [.length](#module_lib/geojson.Position+length) : <code>number</code>
            * [.toJSON()](#module_lib/geojson.Position+toJSON)
            * [.Symbol.iterator()](#module_lib/geojson.Position+Symbol.iterator) ⇒ <code>Generator</code>
        * _static_
            * [.from()](#module_lib/geojson.Position.from)
            * [.fromGoogle(latlng)](#module_lib/geojson.Position.fromGoogle) ⇒ <code>Position</code>
    * [.Geometry](#module_lib/geojson.Geometry)
        * [.from(value)](#module_lib/geojson.Geometry.from)
    * [.LineString](#module_lib/geojson.LineString) ⇐ <code>[Geometry](#module_lib/geojson.Geometry)</code>
        * [new LineString(positions)](#new_module_lib/geojson.LineString_new)
        * [.coordinates](#module_lib/geojson.LineString.LineString+coordinates) : <code>Array.&lt;Position&gt;</code>
    * [.Polygon](#module_lib/geojson.Polygon) ⇐ <code>[Geometry](#module_lib/geojson.Geometry)</code>
        * [new Polygon(...lines)](#new_module_lib/geojson.Polygon_new)
        * _instance_
            * [.coordinates](#module_lib/geojson.Polygon.Polygon+coordinates) : <code>Array.&lt;Array.&lt;Position&gt;&gt;</code>
        * _static_
            * [.from()](#module_lib/geojson.Polygon.from)
            * [.fromGoogle(polygon)](#module_lib/geojson.Polygon.fromGoogle) ⇒ <code>Polygon</code>

<a name="module_lib/geojson.Feature"></a>

### lib/geojson.Feature
An object containing a geometry and some other properties

**Kind**: static class of <code>[lib/geojson](#module_lib/geojson)</code>  

* [.Feature](#module_lib/geojson.Feature)
    * [new Feature(geometry, properties, [id])](#new_module_lib/geojson.Feature_new)
    * [.toJSON()](#module_lib/geojson.Feature+toJSON) ⇒ <code>Object</code>

<a name="new_module_lib/geojson.Feature_new"></a>

#### new Feature(geometry, properties, [id])

| Param | Type |
| --- | --- |
| geometry | <code>Geometry</code> | 
| properties | <code>Object</code> | 
| [id] | <code>any</code> | 

<a name="module_lib/geojson.Feature+toJSON"></a>

#### feature.toJSON() ⇒ <code>Object</code>
**Kind**: instance method of <code>[Feature](#module_lib/geojson.Feature)</code>  
<a name="module_lib/geojson.FeatureCollection"></a>

### lib/geojson.FeatureCollection ⇐ <code>Array</code>
A collection of Features. Acts like it has a GeoJSON shapebut it's just some fluff over an array. Consequently you can useany array methods directly on the FeatureCollection instead ofon FeatureCollection#features.

**Kind**: static class of <code>[lib/geojson](#module_lib/geojson)</code>  
**Extends:** <code>Array</code>  

* [.FeatureCollection](#module_lib/geojson.FeatureCollection) ⇐ <code>Array</code>
    * [new FeatureCollection(features)](#new_module_lib/geojson.FeatureCollection_new)
    * [.features](#module_lib/geojson.FeatureCollection+features) : <code>Array.&lt;Feature&gt;</code>
    * [.toJSON()](#module_lib/geojson.FeatureCollection+toJSON) ⇒ <code>Object</code>

<a name="new_module_lib/geojson.FeatureCollection_new"></a>

#### new FeatureCollection(features)

| Param | Type | Description |
| --- | --- | --- |
| features | <code>Array.&lt;Feature&gt;</code> | an array or iterable of Features |

<a name="module_lib/geojson.FeatureCollection+features"></a>

#### featureCollection.features : <code>Array.&lt;Feature&gt;</code>
returns the array. Setting a value here willclear the array then push the values with a spread operator,meaning an iterator can be used instead of an array.

**Kind**: instance property of <code>[FeatureCollection](#module_lib/geojson.FeatureCollection)</code>  
<a name="module_lib/geojson.FeatureCollection+toJSON"></a>

#### featureCollection.toJSON() ⇒ <code>Object</code>
Called by JSON.stringify. Returns an object that matches theGeoJSON spec.

**Kind**: instance method of <code>[FeatureCollection](#module_lib/geojson.FeatureCollection)</code>  
**Example**  
```js
featureCollection == [featureA, featureB]featureCollection.toJSON() == {  type: 'FeatureCollection',  features: [featureA, featureB]}
```
<a name="module_lib/geojson.Position"></a>

### lib/geojson.Position
Position used for GeoJSON. A position can have many keys.If given an object instead of an array, the first and secondkeys are set from the x and y properties.Position is an iterable object, and as a result can be turned into an arrayby using Array.from

**Kind**: static class of <code>[lib/geojson](#module_lib/geojson)</code>  

* [.Position](#module_lib/geojson.Position)
    * [new Position(value, value[)](#new_module_lib/geojson.Position_new)
    * _instance_
        * [.length](#module_lib/geojson.Position+length) : <code>number</code>
        * [.toJSON()](#module_lib/geojson.Position+toJSON)
        * [.Symbol.iterator()](#module_lib/geojson.Position+Symbol.iterator) ⇒ <code>Generator</code>
    * _static_
        * [.from()](#module_lib/geojson.Position.from)
        * [.fromGoogle(latlng)](#module_lib/geojson.Position.fromGoogle) ⇒ <code>Position</code>

<a name="new_module_lib/geojson.Position_new"></a>

#### new Position(value, value[)

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Array</code> &#124; <code>Object</code> |  |
| value[ | <code>number</code> | axis of coordinate |
| value.x | <code>number</code> | set as value[0] |
| value.y | <code>number</code> | set as value[1] |

<a name="module_lib/geojson.Position+length"></a>

#### position.length : <code>number</code>
number of dimensions in this point. Let's you call push ona position.

**Kind**: instance property of <code>[Position](#module_lib/geojson.Position)</code>  
**Example**  
```js
let position = new Position([12, 34]);[].push.call(position, 56);position.toJSON(); //[12, 34, 56]
```
<a name="module_lib/geojson.Position+toJSON"></a>

#### position.toJSON()
For JSON.stringify serialization

**Kind**: instance method of <code>[Position](#module_lib/geojson.Position)</code>  
<a name="module_lib/geojson.Position+Symbol.iterator"></a>

#### position.Symbol.iterator() ⇒ <code>Generator</code>
Generator function to get values from this Position. Aligns with interator protocol, and allows a position to be easily conveted into anarray.

**Kind**: instance method of <code>[Position](#module_lib/geojson.Position)</code>  
**Example**  
```js
const position = new Position({x: 12, y: 34})Array.from(position) //[12, 34][...position]        //[12, 34]
```
<a name="module_lib/geojson.Position.from"></a>

#### Position.from()
Similar to Promise.resolve(), converts value into a Position

**Kind**: static method of <code>[Position](#module_lib/geojson.Position)</code>  
<a name="module_lib/geojson.Position.fromGoogle"></a>

#### Position.fromGoogle(latlng) ⇒ <code>Position</code>
Converts Google Maps API LatLng to Position

**Kind**: static method of <code>[Position](#module_lib/geojson.Position)</code>  

| Param | Type |
| --- | --- |
| latlng | <code>google.maps.LatLng</code> | 

<a name="module_lib/geojson.Geometry"></a>

### lib/geojson.Geometry
Base class for Geometry objects such as Polygons

**Kind**: static class of <code>[lib/geojson](#module_lib/geojson)</code>  
<a name="module_lib/geojson.Geometry.from"></a>

#### Geometry.from(value)
Similar to Promise.resolve(): converts the value into a Geometry if itisn't one already.

**Kind**: static method of <code>[Geometry](#module_lib/geojson.Geometry)</code>  

| Param | Type |
| --- | --- |
| value | <code>Geometry</code> &#124; <code>\*</code> | 

<a name="module_lib/geojson.LineString"></a>

### lib/geojson.LineString ⇐ <code>[Geometry](#module_lib/geojson.Geometry)</code>
A string of positions that forms a line

**Kind**: static class of <code>[lib/geojson](#module_lib/geojson)</code>  
**Extends:** <code>[Geometry](#module_lib/geojson.Geometry)</code>  

* [.LineString](#module_lib/geojson.LineString) ⇐ <code>[Geometry](#module_lib/geojson.Geometry)</code>
    * [new LineString(positions)](#new_module_lib/geojson.LineString_new)
    * [.coordinates](#module_lib/geojson.LineString.LineString+coordinates) : <code>Array.&lt;Position&gt;</code>

<a name="new_module_lib/geojson.LineString_new"></a>

#### new LineString(positions)

| Param | Type |
| --- | --- |
| positions | <code>Array.&lt;Position&gt;</code> | 

<a name="module_lib/geojson.LineString.LineString+coordinates"></a>

#### lineString.coordinates : <code>Array.&lt;Position&gt;</code>
**Kind**: instance property of <code>[LineString](#module_lib/geojson.LineString)</code>  
<a name="module_lib/geojson.Polygon"></a>

### lib/geojson.Polygon ⇐ <code>[Geometry](#module_lib/geojson.Geometry)</code>
Polygon coordinates contains LineStrings where the last point is equal tothe first point. If multiple lines are specified, the first will be theexterior ring and the others will be holes in the polygon.

**Kind**: static class of <code>[lib/geojson](#module_lib/geojson)</code>  
**Extends:** <code>[Geometry](#module_lib/geojson.Geometry)</code>  

* [.Polygon](#module_lib/geojson.Polygon) ⇐ <code>[Geometry](#module_lib/geojson.Geometry)</code>
    * [new Polygon(...lines)](#new_module_lib/geojson.Polygon_new)
    * _instance_
        * [.coordinates](#module_lib/geojson.Polygon.Polygon+coordinates) : <code>Array.&lt;Array.&lt;Position&gt;&gt;</code>
    * _static_
        * [.from()](#module_lib/geojson.Polygon.from)
        * [.fromGoogle(polygon)](#module_lib/geojson.Polygon.fromGoogle) ⇒ <code>Polygon</code>

<a name="new_module_lib/geojson.Polygon_new"></a>

#### new Polygon(...lines)

| Param | Type |
| --- | --- |
| ...lines | <code>LineString</code> | 

<a name="module_lib/geojson.Polygon.Polygon+coordinates"></a>

#### polygon.coordinates : <code>Array.&lt;Array.&lt;Position&gt;&gt;</code>
**Kind**: instance property of <code>[Polygon](#module_lib/geojson.Polygon)</code>  
<a name="module_lib/geojson.Polygon.from"></a>

#### Polygon.from()
Converts value to a Polygon

**Kind**: static method of <code>[Polygon](#module_lib/geojson.Polygon)</code>  
<a name="module_lib/geojson.Polygon.fromGoogle"></a>

#### Polygon.fromGoogle(polygon) ⇒ <code>Polygon</code>
Converts Google Maps API LatLng to Position

**Kind**: static method of <code>[Polygon](#module_lib/geojson.Polygon)</code>  

| Param | Type |
| --- | --- |
| polygon | <code>google.maps.Polygon</code> | 

