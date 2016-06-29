## Modules

<dl>
<dt><a href="#module_promise-worker">promise-worker</a></dt>
<dd></dd>
</dl>

## Members

<dl>
<dt><a href="#_worker">_worker</a> : <code>Worker</code></dt>
<dd></dd>
<dt><a href="#_callbacks">_callbacks</a> : <code>Map.&lt;number, function()&gt;</code></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#postMessage">postMessage(userMessage)</a> ⇒ <code>Promise.&lt;Object&gt;</code></dt>
<dd><p>Stringifies and sends a given message, returning a promise that
resolves when the worker finishes.</p>
</dd>
</dl>

<a name="module_promise-worker"></a>

## promise-worker
**See**: https://github.com/NotWoods/promise-worker  
<a name="_worker"></a>

## _worker : <code>Worker</code>
**Kind**: global variable  
<a name="_callbacks"></a>

## _callbacks : <code>Map.&lt;number, function()&gt;</code>
**Kind**: global variable  
<a name="postMessage"></a>

## postMessage(userMessage) ⇒ <code>Promise.&lt;Object&gt;</code>
Stringifies and sends a given message, returning a promise thatresolves when the worker finishes.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| userMessage | <code>Object</code> | object to deliver to the worker. |

