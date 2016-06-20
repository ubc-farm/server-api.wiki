## Modules

<dl>
<dt><a href="#module_shared/geo/grid">shared/geo/grid</a></dt>
<dd></dd>
</dl>

## Classes

<dl>
<dt><a href="#DefaultMap">DefaultMap</a> ⇐ <code>Map</code></dt>
<dd><p>A map with a default value</p>
</dd>
</dl>

<a name="module_shared/geo/grid"></a>

## shared/geo/grid

* [shared/geo/grid](#module_shared/geo/grid)
    * [module.exports](#exp_module_shared/geo/grid--module.exports) ⏏
        * [new module.exports(baseWidth, baseHeight, [angle], container)](#new_module_shared/geo/grid--module.exports_new)
        * [.fill()](#module_shared/geo/grid--module.exports+fill) ⇒ <code>Array.&lt;Polygon&gt;</code>
        * [.generate()](#module_shared/geo/grid--module.exports+generate) ⇒ <code>Generator</code>

<a name="exp_module_shared/geo/grid--module.exports"></a>

### module.exports ⏏
**Kind**: Exported class  
<a name="new_module_shared/geo/grid--module.exports_new"></a>

#### new module.exports(baseWidth, baseHeight, [angle], container)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| baseWidth | <code>number</code> | <code>1</code> |  |
| baseHeight | <code>number</code> | <code>1</code> |  |
| [angle] | <code>number</code> | <code>0</code> | angle of the grid |
| container | <code>geom.Polygon</code> |  | containing polygon |

<a name="module_shared/geo/grid--module.exports+fill"></a>

#### module.exports.fill() ⇒ <code>Array.&lt;Polygon&gt;</code>
Using flood-fill algorithm, fill the container with grid squares

**Kind**: instance method of <code>[module.exports](#exp_module_shared/geo/grid--module.exports)</code>  
**Returns**: <code>Array.&lt;Polygon&gt;</code> - array of grid cells  
<a name="module_shared/geo/grid--module.exports+generate"></a>

#### module.exports.generate() ⇒ <code>Generator</code>
Using flood-fill algorithm, fill the container with grid squares

**Kind**: instance method of <code>[module.exports](#exp_module_shared/geo/grid--module.exports)</code>  
**Yields**: <code>Polygon</code> grid cell  
<a name="DefaultMap"></a>

## DefaultMap ⇐ <code>Map</code>
A map with a default value

**Kind**: global class  
**Extends:** <code>Map</code>  

* [DefaultMap](#DefaultMap) ⇐ <code>Map</code>
    * [.get()](#DefaultMap+get)
    * [.insert()](#DefaultMap+insert)

<a name="DefaultMap+get"></a>

### defaultMap.get()
If the index does not exist, return the default instead

**Kind**: instance method of <code>[DefaultMap](#DefaultMap)</code>  
<a name="DefaultMap+insert"></a>

### defaultMap.insert()
Uses an array of key, value pairs (i.e.: Map.entries()) to insert valuesinto this map at the provided keys.

**Kind**: instance method of <code>[DefaultMap](#DefaultMap)</code>  
