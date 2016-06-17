## Modules

<dl>
<dt><a href="#module_backend/routes">backend/routes</a> : <code>Promise.&lt;Array.&lt;Layer&gt;&gt;</code></dt>
<dd><p>Helper module to return route Layers from this folder as a
single promise that resolves with a Layer array</p>
</dd>
</dl>

## Members

<dl>
<dt><a href="#configs">configs</a></dt>
<dd><p>Get all config arrays and objects, then covert
non-promises into promises.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#Layer">Layer</a> : <code>Object</code></dt>
<dd><p>A route configuration similar to koa-route Layers</p>
</dd>
</dl>

<a name="module_backend/routes"></a>

## backend/routes : <code>Promise.&lt;Array.&lt;Layer&gt;&gt;</code>
Helper module to return route Layers from this folder as asingle promise that resolves with a Layer array

<a name="configs"></a>

## configs
Get all config arrays and objects, then covertnon-promises into promises.

**Kind**: global variable  
<a name="Layer"></a>

## Layer : <code>Object</code>
A route configuration similar to koa-route Layers

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| method | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | methods that this route accepts |
| path | <code>string</code> | path for the route, parsed through path-to-regexp |
| middleware | <code>function</code> &#124; <code>Array.&lt;function()&gt;</code> | middleware used for this route |
| opts | <code>Object</code> | options passed to koa-router |
| opts.name | <code>string</code> | name of the route |

