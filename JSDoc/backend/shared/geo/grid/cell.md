## Modules

<dl>
<dt><a href="#module_shared/geo/grid/cell">shared/geo/grid/cell</a></dt>
<dd><p>Represents a square cell of a grid.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#buildPath">buildPath()</a> ⇒ <code>Array.&lt;Coordinate&gt;</code></dt>
<dd><p>Creates a clockwise path from the start
point of the cell.</p>
</dd>
</dl>

<a name="module_shared/geo/grid/cell"></a>

## shared/geo/grid/cell
Represents a square cell of a grid.


* [shared/geo/grid/cell](#module_shared/geo/grid/cell)
    * [module.exports](#exp_module_shared/geo/grid/cell--module.exports) ⏏
        * [new module.exports(start, width, height, angle)](#new_module_shared/geo/grid/cell--module.exports_new)
        * [.weaken()](#module_shared/geo/grid/cell--module.exports+weaken) ⇒ <code>Polygon</code>

<a name="exp_module_shared/geo/grid/cell--module.exports"></a>

### module.exports ⏏
**Kind**: Exported class  
<a name="new_module_shared/geo/grid/cell--module.exports_new"></a>

#### new module.exports(start, width, height, angle)

| Param | Type | Description |
| --- | --- | --- |
| start | <code>Coordinate</code> |  |
| width | <code>number</code> | of cell |
| height | <code>number</code> | of cell |
| angle | <code>number</code> | of baseline, in degrees |

<a name="module_shared/geo/grid/cell--module.exports+weaken"></a>

#### module.exports.weaken() ⇒ <code>Polygon</code>
Weakens the cell because it partially lies outside the container.The weak property can be used to get a partial cell that fits properlyas the extra portion is chopped off.

**Kind**: instance method of <code>[module.exports](#exp_module_shared/geo/grid/cell--module.exports)</code>  
**Returns**: <code>Polygon</code> - smaller cell  
<a name="buildPath"></a>

## buildPath() ⇒ <code>Array.&lt;Coordinate&gt;</code>
Creates a clockwise path from the startpoint of the cell.

**Kind**: global function  
