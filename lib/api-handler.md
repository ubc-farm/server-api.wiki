<a name="module_lib/api-handler"></a>

## lib/api-handler

* [lib/api-handler](#module_lib/api-handler)
    * _static_
        * [.default()](#module_lib/api-handler.default)
    * _inner_
        * [~shallowTransform(json, [flag])](#module_lib/api-handler..shallowTransform) ⇒ <code>Object</code>
        * [~silentTransform(request, [data], [flag])](#module_lib/api-handler..silentTransform)
        * [~prettyPrint(response, [flag])](#module_lib/api-handler..prettyPrint)

<a name="module_lib/api-handler.default"></a>

### lib/api-handler.default()
Route handler function attached to a hapi server.Uses the 'model' property in the route options to referencean Objection.js Model, which is then queried and results are returnedin a format similar to Firebase's database JSON

**Kind**: static method of <code>[lib/api-handler](#module_lib/api-handler)</code>  
<a name="module_lib/api-handler..shallowTransform"></a>

### lib/api-handler~shallowTransform(json, [flag]) ⇒ <code>Object</code>
Transform non-primitive keys in the object to 'true'

**Kind**: inner method of <code>[lib/api-handler](#module_lib/api-handler)</code>  

| Param | Type | Default |
| --- | --- | --- |
| json | <code>Object</code> |  | 
| [flag] | <code>boolean</code> | <code>true</code> | 

<a name="module_lib/api-handler..silentTransform"></a>

### lib/api-handler~silentTransform(request, [data], [flag])
Returns a 204 response

**Kind**: inner method of <code>[lib/api-handler](#module_lib/api-handler)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| request | <code>Request</code> |  |  |
| [data] | <code>any</code> |  | data to return if flag is falsy |
| [flag] | <code>boolean</code> | <code>true</code> |  |

<a name="module_lib/api-handler..prettyPrint"></a>

### lib/api-handler~prettyPrint(response, [flag])
Adds a pretty print adjustment to the response for JSON strinification

**Kind**: inner method of <code>[lib/api-handler](#module_lib/api-handler)</code>  

| Param | Type | Default |
| --- | --- | --- |
| response | <code>Reply</code> |  | 
| [flag] | <code>boolean</code> | <code>true</code> | 

