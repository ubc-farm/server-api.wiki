<a name="module_backend/render/helper"></a>

## backend/render/helper

* [backend/render/helper](#module_backend/render/helper)
    * [.stream(filename, [data])](#module_backend/render/helper.stream) ⇒ <code>stream.Readable</code>
    * [.promise(filename, [data])](#module_backend/render/helper.promise) ⇒ <code>Promise.&lt;string&gt;</code>

<a name="module_backend/render/helper.stream"></a>

### backend/render/helper.stream(filename, [data]) ⇒ <code>stream.Readable</code>
Streams out template

**Kind**: static method of <code>[backend/render/helper](#module_backend/render/helper)</code>  
**Returns**: <code>stream.Readable</code> - output of rendering  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| filename | <code>string</code> |  | path to file |
| [data] | <code>Object</code> | <code>{}</code> | passed to template |

<a name="module_backend/render/helper.promise"></a>

### backend/render/helper.promise(filename, [data]) ⇒ <code>Promise.&lt;string&gt;</code>
Returns rendered template as promise

**Kind**: static method of <code>[backend/render/helper](#module_backend/render/helper)</code>  
**Returns**: <code>Promise.&lt;string&gt;</code> - output of rendering  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| filename | <code>string</code> |  | path to file |
| [data] | <code>Object</code> | <code>{}</code> | passed to template |

