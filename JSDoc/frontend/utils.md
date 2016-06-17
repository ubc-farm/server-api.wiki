<a name="module_frontend/utils"></a>

## frontend/utils
Utility functions


* [frontend/utils](#module_frontend/utils)
    * ~~[exports.](#exp_module_frontend/utils--exports.) ⏏~~
        * [.domReady](#module_frontend/utils--exports..domReady) : <code>Promise.&lt;void&gt;</code>

<a name="exp_module_frontend/utils--exports."></a>

### ~~exports. ⏏~~
***Deprecated***

Creates a promise that can be resolved from the outside.

**Kind**: Exported class  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| promise | <code>Promise</code> | the promise |
| resolve | <code>function</code> | resolves the promise |
| reject | <code>function</code> | rejects the promise |

<a name="module_frontend/utils--exports..domReady"></a>

#### exports..domReady : <code>Promise.&lt;void&gt;</code>
Resolves when the DOM is ready to interact with

**Kind**: static constant of <code>[exports.](#exp_module_frontend/utils--exports.)</code>  
**See**: [https://github.com/jakearchibald/offline-wikipedia](https://github.com/jakearchibald/offline-wikipedia)  
**Author:** Jake Archibald  
