<a name="module_frontend/map/editor-grid-render"></a>

## frontend/map/editor-grid-render

* [frontend/map/editor-grid-render](#module_frontend/map/editor-grid-render)
    * _static_
        * [.setActive(polygon, gridOptions)](#module_frontend/map/editor-grid-render.setActive)
        * [.buildGrid(path, [gridSpec], [worker])](#module_frontend/map/editor-grid-render.buildGrid) ⇒ <code>Promise.&lt;Data.FeatureOptions&gt;</code>
        * [.mergeGrid(cells)](#module_frontend/map/editor-grid-render.mergeGrid) ⇒ <code>Promise.&lt;Data.FeatureOptions&gt;</code>
    * _inner_
        * [~defaultGrid](#module_frontend/map/editor-grid-render..defaultGrid)

<a name="module_frontend/map/editor-grid-render.setActive"></a>

### frontend/map/editor-grid-render.setActive(polygon, gridOptions)
Display a grid on the selected polygon

**Kind**: static method of <code>[frontend/map/editor-grid-render](#module_frontend/map/editor-grid-render)</code>  

| Param | Type |
| --- | --- |
| polygon | <code>google.maps.Polygon</code> | 
| gridOptions | <code>Object</code> | 

<a name="module_frontend/map/editor-grid-render.buildGrid"></a>

### frontend/map/editor-grid-render.buildGrid(path, [gridSpec], [worker]) ⇒ <code>Promise.&lt;Data.FeatureOptions&gt;</code>
Sends grid data off to a web worker thenresolves with a new grid data feature for the map

**Kind**: static method of <code>[frontend/map/editor-grid-render](#module_frontend/map/editor-grid-render)</code>  
**Returns**: <code>Promise.&lt;Data.FeatureOptions&gt;</code> - grid as a feature  
**See**: module:workers/grid.js  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>GeoJSON.Polygon</code> | path of containing polygon |
| [gridSpec] | <code>Object</code> |  |
| [worker] | <code>ModuleWorker</code> | override the worker |

<a name="module_frontend/map/editor-grid-render.mergeGrid"></a>

### frontend/map/editor-grid-render.mergeGrid(cells) ⇒ <code>Promise.&lt;Data.FeatureOptions&gt;</code>
Uses a web worker to merge the polygons in the iterable.

**Kind**: static method of <code>[frontend/map/editor-grid-render](#module_frontend/map/editor-grid-render)</code>  
**Returns**: <code>Promise.&lt;Data.FeatureOptions&gt;</code> - merged cell grid  

| Param | Type |
| --- | --- |
| cells | <code>Iterable.&lt;GeoJSON.Polygon&gt;</code> | 

<a name="module_frontend/map/editor-grid-render..defaultGrid"></a>

### frontend/map/editor-grid-render~defaultGrid
Default settings for the grid

**Kind**: inner constant of <code>[frontend/map/editor-grid-render](#module_frontend/map/editor-grid-render)</code>  
**See**: module:frontend/workers/grid  
