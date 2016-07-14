<a name="module_lib/module-worker"></a>

# lib/module-worker

* [lib/module-worker](#module_lib/module-worker)
    * _static_
        * [.default](#module_lib/module-worker.default) ⇐ <code>PromiseWorker</code>
            * [new ModuleWorker(url)](#new_module_lib/module-worker.default_new)
            * [.postMessage()](#module_lib/module-worker.default+postMessage) ⇒ <code>Promise</code>
    * _inner_
        * [~PromiseWorker](#module_lib/module-worker..PromiseWorker)
            * [new PromiseWorker(file)](#new_module_lib/module-worker..PromiseWorker_new)
            * [.postMessage(userMessage)](#module_lib/module-worker..PromiseWorker+postMessage) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [~_worker](#module_lib/module-worker.._worker) : <code>Worker</code>
        * [~_callbacks](#module_lib/module-worker.._callbacks) : <code>Map.&lt;number, function()&gt;</code>

<a name="module_lib/module-worker.default"></a>

## lib/module-worker.default ⇐ <code>PromiseWorker</code>
Web Worker that lets you use ES6 modules via SystemJS. This extends PromiseWorker by loading a middleman file (system-worker.js), which then opens the module file you passed to the constructor. Because of this,you can only pass URLs, not existing Workers.

**Kind**: static class of <code>[lib/module-worker](#module_lib/module-worker)</code>  
**Extends:** <code>PromiseWorker</code>  

* [.default](#module_lib/module-worker.default) ⇐ <code>PromiseWorker</code>
    * [new ModuleWorker(url)](#new_module_lib/module-worker.default_new)
    * [.postMessage()](#module_lib/module-worker.default+postMessage) ⇒ <code>Promise</code>

<a name="new_module_lib/module-worker.default_new"></a>

### new ModuleWorker(url)

| Param | Type | Description |
| --- | --- | --- |
| url | <code>string</code> | to file |

<a name="module_lib/module-worker.default+postMessage"></a>

### default.postMessage() ⇒ <code>Promise</code>
Post a message to the worker.

**Kind**: instance method of <code>[default](#module_lib/module-worker.default)</code>  
**Returns**: <code>Promise</code> - promise that resolves when reigster returns a value.  
<a name="module_lib/module-worker..PromiseWorker"></a>

## lib/module-worker~PromiseWorker
A Web Worker that returns a promise when calling postMessage.Additionally stringifies messages for performance.

**Kind**: inner class of <code>[lib/module-worker](#module_lib/module-worker)</code>  
**See**: https://github.com/NotWoods/promise-worker  

* [~PromiseWorker](#module_lib/module-worker..PromiseWorker)
    * [new PromiseWorker(file)](#new_module_lib/module-worker..PromiseWorker_new)
    * [.postMessage(userMessage)](#module_lib/module-worker..PromiseWorker+postMessage) ⇒ <code>Promise.&lt;Object&gt;</code>

<a name="new_module_lib/module-worker..PromiseWorker_new"></a>

### new PromiseWorker(file)

| Param | Type | Description |
| --- | --- | --- |
| file | <code>DOMString</code> &#124; <code>Worker</code> | url to worker script |

<a name="module_lib/module-worker..PromiseWorker+postMessage"></a>

### promiseWorker.postMessage(userMessage) ⇒ <code>Promise.&lt;Object&gt;</code>
Stringifies and sends a given message, returning a promise thatresolves when the worker finishes.

**Kind**: instance method of <code>[PromiseWorker](#module_lib/module-worker..PromiseWorker)</code>  

| Param | Type | Description |
| --- | --- | --- |
| userMessage | <code>Object</code> | object to deliver to the worker. |

<a name="module_lib/module-worker.._worker"></a>

## lib/module-worker~_worker : <code>Worker</code>
**Kind**: inner property of <code>[lib/module-worker](#module_lib/module-worker)</code>  
<a name="module_lib/module-worker.._callbacks"></a>

## lib/module-worker~_callbacks : <code>Map.&lt;number, function()&gt;</code>
**Kind**: inner property of <code>[lib/module-worker](#module_lib/module-worker)</code>  
