## Modules

<dl>
<dt><a href="#module_lib/geojson">lib/geojson</a></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#from">from(value)</a></dt>
<dd><p>Similar to Promise.resolve(): converts the value into a Geometry if it
isn&#39;t one already.</p>
</dd>
<dt><a href="#from">from()</a></dt>
<dd><p>Converts value to a Polygon</p>
</dd>
<dt><a href="#fromGoogle">fromGoogle(polygon)</a> ⇒ <code>Polygon</code></dt>
<dd><p>Converts Google Maps API LatLng to Position</p>
</dd>
<dt><a href="#from">from()</a></dt>
<dd><p>Similar to Promise.resolve(), converts value into a Position</p>
</dd>
<dt><a href="#fromGoogle">fromGoogle(latlng)</a> ⇒ <code>Position</code></dt>
<dd><p>Converts Google Maps API LatLng to Position</p>
</dd>
<dt><a href="#toJSON">toJSON()</a></dt>
<dd><p>For JSON.stringify serialization</p>
</dd>
<dt><a href="#values">values()</a> ⇒ <code>Generator</code></dt>
<dd><p>Generator function to get values from this Position.</p>
</dd>
</dl>

<a name="module_lib/geojson"></a>

## lib/geojson
<a name="from"></a>

## from(value)
Similar to Promise.resolve(): converts the value into a Geometry if itisn't one already.

**Kind**: global function  

| Param | Type |
| --- | --- |
| value | <code>Geometry</code> &#124; <code>\*</code> | 

<a name="from"></a>

## from()
Converts value to a Polygon

**Kind**: global function  
<a name="fromGoogle"></a>

## fromGoogle(polygon) ⇒ <code>Polygon</code>
Converts Google Maps API LatLng to Position

**Kind**: global function  

| Param | Type |
| --- | --- |
| polygon | <code>google.maps.Polygon</code> | 

<a name="from"></a>

## from()
Similar to Promise.resolve(), converts value into a Position

**Kind**: global function  
<a name="fromGoogle"></a>

## fromGoogle(latlng) ⇒ <code>Position</code>
Converts Google Maps API LatLng to Position

**Kind**: global function  

| Param | Type |
| --- | --- |
| latlng | <code>google.maps.LatLng</code> | 

<a name="toJSON"></a>

## toJSON()
For JSON.stringify serialization

**Kind**: global function  
<a name="values"></a>

## values() ⇒ <code>Generator</code>
Generator function to get values from this Position.

**Kind**: global function  
