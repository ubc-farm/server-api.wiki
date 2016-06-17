## Modules

<dl>
<dt><a href="#module_backend/routes/static">backend/routes/static</a> : <code><a href="#Layer">Array.&lt;Layer&gt;</a></code></dt>
<dd><p>Sets up routes that correspond to folders with static content:
/assets, /js, /css, and files in the root.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#sendFile">sendFile()</a></dt>
<dd><p>Uses koa-send to send a file.</p>
</dd>
<dt><a href="#sendSigned">sendSigned()</a></dt>
<dd><p>Either mark that a file has been signed with a content hash,
or add an etag with a content hash.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#Layer">Layer</a> : <code>Object</code></dt>
<dd><p>A route configuration similar to koa-route Layers</p>
</dd>
</dl>

<a name="module_backend/routes/static"></a>

## backend/routes/static : <code>[Array.&lt;Layer&gt;](#Layer)</code>
Sets up routes that correspond to folders with static content:/assets, /js, /css, and files in the root.

<a name="sendFile"></a>

## sendFile()
Uses koa-send to send a file.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| ctx.signed | <code>boolean</code> | if the file has a content hash |

<a name="sendSigned"></a>

## sendSigned()
Either mark that a file has been signed with a content hash,or add an etag with a content hash.

**Kind**: global function  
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

