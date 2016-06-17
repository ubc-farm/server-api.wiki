<a name="module_shared/geo/coord/coord"></a>

## ~~shared/geo/coord/coord~~
***Deprecated***

Adds some helper functionality to make conversionbetween jsts Coordinates and Google Maps LatLngs easier.


* ~~[shared/geo/coord/coord](#module_shared/geo/coord/coord)~~
    * [module.exports](#exp_module_shared/geo/coord/coord--module.exports) ⏏
        * [new module.exports(x, y, x[0, x[1)](#new_module_shared/geo/coord/coord--module.exports_new)
        * _instance_
            * [.toLiteral()](#module_shared/geo/coord/coord--module.exports+toLiteral) ⇒ <code>LatLngLiteral</code>
            * [.toString()](#module_shared/geo/coord/coord--module.exports+toString)
            * [.toArray()](#module_shared/geo/coord/coord--module.exports+toArray)
        * _static_
            * [.parse(value, deep)](#module_shared/geo/coord/coord--module.exports.parse)

<a name="exp_module_shared/geo/coord/coord--module.exports"></a>

### module.exports ⏏
**Kind**: Exported class  
<a name="new_module_shared/geo/coord/coord--module.exports_new"></a>

#### new module.exports(x, y, x[0, x[1)
Takes either seperate lat and lng floats,or an object with lat and lng/long keys

**Throws**:

- if given bad arguments


| Param | Type | Description |
| --- | --- | --- |
| x | <code>number</code> &#124; <code>Object</code> &#124; <code>Array</code> | latitude, or object |
| y | <code>number</code> | longitude |
| x.lat | <code>number</code> | latitude, when lat is an object |
| x.lng | <code>number</code> | longitude |
| x.long | <code>number</code> | alias for lng |
| x.x | <code>number</code> | alias for lat |
| x.y | <code>number</code> | alias for lng |
| x[0 | <code>number</code> | latitude, when lat is an array |
| x[1 | <code>number</code> | longitude |

<a name="module_shared/geo/coord/coord--module.exports+toLiteral"></a>

#### module.exports.toLiteral() ⇒ <code>LatLngLiteral</code>
Creates LatLngLiteral object from coordinates

**Kind**: instance method of <code>[module.exports](#exp_module_shared/geo/coord/coord--module.exports)</code>  
<a name="module_shared/geo/coord/coord--module.exports+toString"></a>

#### module.exports.toString()
Create coordinate string

**Kind**: instance method of <code>[module.exports](#exp_module_shared/geo/coord/coord--module.exports)</code>  
<a name="module_shared/geo/coord/coord--module.exports+toArray"></a>

#### module.exports.toArray()
Creates array form of coordinates, such as for GeoJSON

**Kind**: instance method of <code>[module.exports](#exp_module_shared/geo/coord/coord--module.exports)</code>  
<a name="module_shared/geo/coord/coord--module.exports.parse"></a>

#### module.exports.parse(value, deep)
Helper function to parse a LatLng. Like Promise.resolve,it either returns the LatLng or converts the value to one.

**Kind**: static method of <code>[module.exports](#exp_module_shared/geo/coord/coord--module.exports)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| value | <code>Coordinate</code> &#124; <code>Array</code> &#124; <code>Object</code> |  |  |
| deep | <code>boolean</code> | <code>false</code> | wheter or not to convert jsts coordinates to this type. |

