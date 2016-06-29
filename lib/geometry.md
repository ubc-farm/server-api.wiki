## Modules

<dl>
<dt><a href="#module_lib/geometry">lib/geometry</a></dt>
<dd></dd>
<dt><a href="#module_SphericalGeometry">SphericalGeometry</a></dt>
<dd><p>Calculation helpers that match up with Google Maps API</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#toDegrees">toDegrees()</a></dt>
<dd><p>Replaces jsts.algorithm.Angle since it seems to be missing right now.
Utility functions for working with angles. Unless otherwise noted, 
methods in this class express angles in radians.</p>
</dd>
</dl>

<a name="module_lib/geometry"></a>

## lib/geometry
<a name="module_SphericalGeometry"></a>

## SphericalGeometry
Calculation helpers that match up with Google Maps API

**See**: https://github.com/NotWoods/spherical-geometry-js  
**Todo**

- [ ] merge with spherical-geometry-js


* [SphericalGeometry](#module_SphericalGeometry)
    * [.radius](#module_SphericalGeometry.radius)
    * [.distanceBetween(x, y)](#module_SphericalGeometry.distanceBetween) ⇒ <code>number</code>
    * [.computeHeading(x, y)](#module_SphericalGeometry.computeHeading) ⇒ <code>number</code>
    * [.offset(startPoint, distance, heading)](#module_SphericalGeometry.offset) ⇒ <code>Coordinate</code>
    * [.interpolate(_from, to, fraction)](#module_SphericalGeometry.interpolate)
    * [.interpolateBy(length)](#module_SphericalGeometry.interpolateBy)

<a name="module_SphericalGeometry.radius"></a>

### SphericalGeometry.radius
Radius of earth, same as Google Maps API

**Kind**: static constant of <code>[SphericalGeometry](#module_SphericalGeometry)</code>  
<a name="module_SphericalGeometry.distanceBetween"></a>

### SphericalGeometry.distanceBetween(x, y) ⇒ <code>number</code>
Returns distance from point x to point yPorted from Google Maps API

**Kind**: static method of <code>[SphericalGeometry](#module_SphericalGeometry)</code>  
**Returns**: <code>number</code> - distance in meters  

| Param | Type |
| --- | --- |
| x | <code>Coordinate</code> | 
| y | <code>Coordinate</code> | 

<a name="module_SphericalGeometry.computeHeading"></a>

### SphericalGeometry.computeHeading(x, y) ⇒ <code>number</code>
Returns heading from point x to point yPorted from Google Maps API

**Kind**: static method of <code>[SphericalGeometry](#module_SphericalGeometry)</code>  
**Returns**: <code>number</code> - heading  

| Param | Type |
| --- | --- |
| x | <code>Coordinate</code> | 
| y | <code>Coordinate</code> | 

<a name="module_SphericalGeometry.offset"></a>

### SphericalGeometry.offset(startPoint, distance, heading) ⇒ <code>Coordinate</code>
Returns destination from the starting point down the givendistance and heading. Pulled from Google Maps API

**Kind**: static method of <code>[SphericalGeometry](#module_SphericalGeometry)</code>  
**Returns**: <code>Coordinate</code> - destination  

| Param | Type |
| --- | --- |
| startPoint | <code>Coordinate</code> | 
| distance | <code>number</code> | 
| heading | <code>number</code> | 

<a name="module_SphericalGeometry.interpolate"></a>

### SphericalGeometry.interpolate(_from, to, fraction)
Returns a point at a percentage between from and to.Pulled from Google Maps API

**Kind**: static method of <code>[SphericalGeometry](#module_SphericalGeometry)</code>  

| Param | Type | Description |
| --- | --- | --- |
| _from | <code>Coordinate</code> |  |
| to | <code>Coordinate</code> |  |
| fraction | <code>number</code> | from 0 to 1 |

<a name="module_SphericalGeometry.interpolateBy"></a>

### SphericalGeometry.interpolateBy(length)
Helper function that interpolates by a lengthinstead of a percentage

**Kind**: static method of <code>[SphericalGeometry](#module_SphericalGeometry)</code>  

| Param | Type | Description |
| --- | --- | --- |
| length | <code>number</code> | in meters |

<a name="toDegrees"></a>

## toDegrees()
Replaces jsts.algorithm.Angle since it seems to be missing right now.Utility functions for working with angles. Unless otherwise noted, methods in this class express angles in radians.

**Kind**: global function  
**See**: http://bjornharrtell.github.io/jsts/doc/api/jsts.algorithm.Angle.html  
