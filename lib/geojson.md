<a name="module_lib/geojson"></a>

## lib/geojson

* [lib/geojson](#module_lib/geojson)
    * [~Position](#module_lib/geojson..Position)
        * [new Position(value, value[)](#new_module_lib/geojson..Position_new)
        * _instance_
            * [.toJSON()](#module_lib/geojson..Position+toJSON)
            * [.values()](#module_lib/geojson..Position+values) ⇒ <code>Generator</code>
            * [.Symbol.iterator()](#module_lib/geojson..Position+Symbol.iterator)
        * _static_
            * [.from()](#module_lib/geojson..Position.from)
            * [.fromGoogle(latlng)](#module_lib/geojson..Position.fromGoogle) ⇒ <code>Position</code>
    * [~LineString](#module_lib/geojson..LineString)
        * [new LineString(positions)](#new_module_lib/geojson..LineString_new)
        * [.coordinates](#module_lib/geojson..LineString.LineString+coordinates) : <code>Array.&lt;Position&gt;</code>
    * [~Polygon](#module_lib/geojson..Polygon)
        * [new Polygon(...lines)](#new_module_lib/geojson..Polygon_new)
        * _instance_
            * [.coordinates](#module_lib/geojson..Polygon.Polygon+coordinates) : <code>Array.&lt;Array.&lt;Position&gt;&gt;</code>
        * _static_
            * [.from()](#module_lib/geojson..Polygon.from)
            * [.fromGoogle(polygon)](#module_lib/geojson..Polygon.fromGoogle) ⇒ <code>Polygon</code>

<a name="module_lib/geojson..Position"></a>

### lib/geojson~Position
Position used for GeoJSON. A position can have many keys.If given an object instead of an array, the first and secondkeys are set from the x and y properties.Position is an iterable object, and as a result can be turned into an arrayby using Array.from

**Kind**: inner class of <code>[lib/geojson](#module_lib/geojson)</code>  

* [~Position](#module_lib/geojson..Position)
    * [new Position(value, value[)](#new_module_lib/geojson..Position_new)
    * _instance_
        * [.toJSON()](#module_lib/geojson..Position+toJSON)
        * [.values()](#module_lib/geojson..Position+values) ⇒ <code>Generator</code>
        * [.Symbol.iterator()](#module_lib/geojson..Position+Symbol.iterator)
    * _static_
        * [.from()](#module_lib/geojson..Position.from)
        * [.fromGoogle(latlng)](#module_lib/geojson..Position.fromGoogle) ⇒ <code>Position</code>

<a name="new_module_lib/geojson..Position_new"></a>

#### new Position(value, value[)

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Array</code> &#124; <code>Object</code> |  |
| value[ | <code>number</code> | axis of coordinate |
| value.x | <code>number</code> | set as value[0] |
| value.y | <code>number</code> | set as value[1] |

<a name="module_lib/geojson..Position+toJSON"></a>

#### position.toJSON()
For JSON.stringify serialization

**Kind**: instance method of <code>[Position](#module_lib/geojson..Position)</code>  
<a name="module_lib/geojson..Position+values"></a>

#### position.values() ⇒ <code>Generator</code>
Generator function to get values from this Position.

**Kind**: instance method of <code>[Position](#module_lib/geojson..Position)</code>  
<a name="module_lib/geojson..Position+Symbol.iterator"></a>

#### position.Symbol.iterator()
Interator protocolor function

**Kind**: instance method of <code>[Position](#module_lib/geojson..Position)</code>  
<a name="module_lib/geojson..Position.from"></a>

#### Position.from()
Similar to Promise.resolve(), converts value into a Position

**Kind**: static method of <code>[Position](#module_lib/geojson..Position)</code>  
<a name="module_lib/geojson..Position.fromGoogle"></a>

#### Position.fromGoogle(latlng) ⇒ <code>Position</code>
Converts Google Maps API LatLng to Position

**Kind**: static method of <code>[Position](#module_lib/geojson..Position)</code>  

| Param | Type |
| --- | --- |
| latlng | <code>google.maps.LatLng</code> | 

<a name="module_lib/geojson..LineString"></a>

### lib/geojson~LineString
A string of positions that forms a line

**Kind**: inner class of <code>[lib/geojson](#module_lib/geojson)</code>  

* [~LineString](#module_lib/geojson..LineString)
    * [new LineString(positions)](#new_module_lib/geojson..LineString_new)
    * [.coordinates](#module_lib/geojson..LineString.LineString+coordinates) : <code>Array.&lt;Position&gt;</code>

<a name="new_module_lib/geojson..LineString_new"></a>

#### new LineString(positions)

| Param | Type |
| --- | --- |
| positions | <code>Array.&lt;Position&gt;</code> | 

<a name="module_lib/geojson..LineString.LineString+coordinates"></a>

#### lineString.coordinates : <code>Array.&lt;Position&gt;</code>
**Kind**: instance property of <code>[LineString](#module_lib/geojson..LineString)</code>  
<a name="module_lib/geojson..Polygon"></a>

### lib/geojson~Polygon
Polygon coordinates contains LineStrings where the last point is equal tothe first point. If multiple lines are specified, the first will be theexterior ring and the others will be holes in the polygon.

**Kind**: inner class of <code>[lib/geojson](#module_lib/geojson)</code>  

* [~Polygon](#module_lib/geojson..Polygon)
    * [new Polygon(...lines)](#new_module_lib/geojson..Polygon_new)
    * _instance_
        * [.coordinates](#module_lib/geojson..Polygon.Polygon+coordinates) : <code>Array.&lt;Array.&lt;Position&gt;&gt;</code>
    * _static_
        * [.from()](#module_lib/geojson..Polygon.from)
        * [.fromGoogle(polygon)](#module_lib/geojson..Polygon.fromGoogle) ⇒ <code>Polygon</code>

<a name="new_module_lib/geojson..Polygon_new"></a>

#### new Polygon(...lines)

| Param | Type |
| --- | --- |
| ...lines | <code>LineString</code> | 

<a name="module_lib/geojson..Polygon.Polygon+coordinates"></a>

#### polygon.coordinates : <code>Array.&lt;Array.&lt;Position&gt;&gt;</code>
**Kind**: instance property of <code>[Polygon](#module_lib/geojson..Polygon)</code>  
<a name="module_lib/geojson..Polygon.from"></a>

#### Polygon.from()
Converts value to a Polygon

**Kind**: static method of <code>[Polygon](#module_lib/geojson..Polygon)</code>  
<a name="module_lib/geojson..Polygon.fromGoogle"></a>

#### Polygon.fromGoogle(polygon) ⇒ <code>Polygon</code>
Converts Google Maps API LatLng to Position

**Kind**: static method of <code>[Polygon](#module_lib/geojson..Polygon)</code>  

| Param | Type |
| --- | --- |
| polygon | <code>google.maps.Polygon</code> | 

