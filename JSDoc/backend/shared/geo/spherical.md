<a name="module_shared/geo/spherical"></a>

## shared/geo/spherical
Calculation helpers that match up with Google Maps API

**See**: https://github.com/NotWoods/spherical-geometry-js  
**Todo**

- [ ] merge with spherical-geometry-js


* [shared/geo/spherical](#module_shared/geo/spherical)
    * [.radius](#module_shared/geo/spherical.radius)
    * [.distanceBetween(x, y)](#module_shared/geo/spherical.distanceBetween) ⇒ <code>number</code>
    * [.computeHeading(x, y)](#module_shared/geo/spherical.computeHeading) ⇒ <code>number</code>
    * [.offset(startPoint, distance, heading)](#module_shared/geo/spherical.offset) ⇒ <code>Coordinate</code>
    * [.interpolate(_from, to, fraction)](#module_shared/geo/spherical.interpolate)
    * [.interpolateBy(length)](#module_shared/geo/spherical.interpolateBy)

<a name="module_shared/geo/spherical.radius"></a>

### shared/geo/spherical.radius
Radius of earth, same as Google Maps API

**Kind**: static constant of <code>[shared/geo/spherical](#module_shared/geo/spherical)</code>  
<a name="module_shared/geo/spherical.distanceBetween"></a>

### shared/geo/spherical.distanceBetween(x, y) ⇒ <code>number</code>
Returns distance from point x to point yPorted from Google Maps API

**Kind**: static method of <code>[shared/geo/spherical](#module_shared/geo/spherical)</code>  
**Returns**: <code>number</code> - distance in meters  

| Param | Type |
| --- | --- |
| x | <code>Coordinate</code> | 
| y | <code>Coordinate</code> | 

<a name="module_shared/geo/spherical.computeHeading"></a>

### shared/geo/spherical.computeHeading(x, y) ⇒ <code>number</code>
Returns heading from point x to point yPorted from Google Maps API

**Kind**: static method of <code>[shared/geo/spherical](#module_shared/geo/spherical)</code>  
**Returns**: <code>number</code> - heading  

| Param | Type |
| --- | --- |
| x | <code>Coordinate</code> | 
| y | <code>Coordinate</code> | 

<a name="module_shared/geo/spherical.offset"></a>

### shared/geo/spherical.offset(startPoint, distance, heading) ⇒ <code>Coordinate</code>
Returns destination from the starting point down the givendistance and heading. Pulled from Google Maps API

**Kind**: static method of <code>[shared/geo/spherical](#module_shared/geo/spherical)</code>  
**Returns**: <code>Coordinate</code> - destination  

| Param | Type |
| --- | --- |
| startPoint | <code>Coordinate</code> | 
| distance | <code>number</code> | 
| heading | <code>number</code> | 

<a name="module_shared/geo/spherical.interpolate"></a>

### shared/geo/spherical.interpolate(_from, to, fraction)
Returns a point at a percentage between from and to.Pulled from Google Maps API

**Kind**: static method of <code>[shared/geo/spherical](#module_shared/geo/spherical)</code>  

| Param | Type | Description |
| --- | --- | --- |
| _from | <code>Coordinate</code> |  |
| to | <code>Coordinate</code> |  |
| fraction | <code>number</code> | from 0 to 1 |

<a name="module_shared/geo/spherical.interpolateBy"></a>

### shared/geo/spherical.interpolateBy(length)
Helper function that interpolates by a lengthinstead of a percentage

**Kind**: static method of <code>[shared/geo/spherical](#module_shared/geo/spherical)</code>  

| Param | Type | Description |
| --- | --- | --- |
| length | <code>number</code> | in meters |

