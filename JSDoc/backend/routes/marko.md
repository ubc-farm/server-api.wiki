## Modules

<dl>
<dt><a href="#module_backend/routes/marko">backend/routes/marko</a> : <code>Promise.&lt;Array.&lt;Layer&gt;&gt;</code></dt>
<dd><p>Gets list of marko folders as routes then creates Layer routes
that correspond to each folder. The route middleware
is in the render folder.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#Layer">Layer</a> : <code>Object</code></dt>
<dd><p>A route configuration similar to koa-route Layers</p>
</dd>
</dl>

<a name="module_backend/routes/marko"></a>

## backend/routes/marko : <code>Promise.&lt;Array.&lt;Layer&gt;&gt;</code>
Gets list of marko folders as routes then creates Layer routesthat correspond to each folder. The route middlewareis in the render folder.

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

