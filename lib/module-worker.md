## Modules

<dl>
<dt><a href="#module_lib/module-worker">lib/module-worker</a></dt>
<dd></dd>
<dt><a href="#module_frontend/workers/promise/system">frontend/workers/promise/system</a> ⇐ <code>PromiseWorker</code></dt>
<dd><p>Web Worker that lets you use ES6 modules via SystemJS. This extends 
PromiseWorker by loading a middleman file (system-worker.js), which 
then opens the module file you passed to the constructor. Because of this,
you can only pass URLs, not existing Workers.</p>
</dd>
</dl>

<a name="module_lib/module-worker"></a>

## lib/module-worker
<a name="module_frontend/workers/promise/system"></a>

## frontend/workers/promise/system ⇐ <code>PromiseWorker</code>
Web Worker that lets you use ES6 modules via SystemJS. This extends PromiseWorker by loading a middleman file (system-worker.js), which then opens the module file you passed to the constructor. Because of this,you can only pass URLs, not existing Workers.

**Extends:** <code>PromiseWorker</code>  

* [frontend/workers/promise/system](#module_frontend/workers/promise/system) ⇐ <code>PromiseWorker</code>
    * [module.exports](#exp_module_frontend/workers/promise/system--module.exports) ⏏
        * [new module.exports(url)](#new_module_frontend/workers/promise/system--module.exports_new)
        * [.postMessage()](#module_frontend/workers/promise/system--module.exports+postMessage) ⇒ <code>Promise</code>

<a name="exp_module_frontend/workers/promise/system--module.exports"></a>

### module.exports ⏏
**Kind**: Exported class  
<a name="new_module_frontend/workers/promise/system--module.exports_new"></a>

#### new module.exports(url)

| Param | Type | Description |
| --- | --- | --- |
| url | <code>string</code> | to file |

<a name="module_frontend/workers/promise/system--module.exports+postMessage"></a>

#### module.exports.postMessage() ⇒ <code>Promise</code>
Post a message to the worker.

**Kind**: instance method of <code>[module.exports](#exp_module_frontend/workers/promise/system--module.exports)</code>  
**Returns**: <code>Promise</code> - promise that resolves when reigster returns a value.  
