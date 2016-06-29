<a name="module_lib/collection"></a>

## lib/collection

* [lib/collection](#module_lib/collection)
    * [module.exports](#exp_module_lib/collection--module.exports) ⇐ <code>Set</code> ⏏
        * [.clear()](#module_lib/collection--module.exports+clear)
        * [.getAt(index)](#module_lib/collection--module.exports+getAt) ⇒ <code>any</code> &#124; <code>undefined</code>
        * [.getKey(key)](#module_lib/collection--module.exports+getKey) ⇒ <code>any</code>
        * [.deleteAt(index)](#module_lib/collection--module.exports+deleteAt) ⇒ <code>any</code>
        * [.deleteKey(key)](#module_lib/collection--module.exports+deleteKey) ⇒ <code>any</code>
        * [.hasKey(key)](#module_lib/collection--module.exports+hasKey) ⇒ <code>boolean</code>
        * [.set(key, value)](#module_lib/collection--module.exports+set) ⇒ <code>boolean</code>
        * [.add(value)](#module_lib/collection--module.exports+add) ⇒ <code>string</code> &#124; <code>boolean</code>

<a name="exp_module_lib/collection--module.exports"></a>

### module.exports ⇐ <code>Set</code> ⏏
**Kind**: Exported class  
**Extends:** <code>Set</code>  
<a name="module_lib/collection--module.exports+clear"></a>

#### module.exports.clear()
Removes all elements from the collection

**Kind**: instance method of <code>[module.exports](#exp_module_lib/collection--module.exports)</code>  
<a name="module_lib/collection--module.exports+getAt"></a>

#### module.exports.getAt(index) ⇒ <code>any</code> &#124; <code>undefined</code>
**Kind**: instance method of <code>[module.exports](#exp_module_lib/collection--module.exports)</code>  
**Returns**: <code>any</code> &#124; <code>undefined</code> - the value associated to the index, or undefined if there is none  

| Param | Type |
| --- | --- |
| index | <code>number</code> | 

<a name="module_lib/collection--module.exports+getKey"></a>

#### module.exports.getKey(key) ⇒ <code>any</code>
**Kind**: instance method of <code>[module.exports](#exp_module_lib/collection--module.exports)</code>  
**Returns**: <code>any</code> - the value associated to the key  
**Throws**:

- <code>RangeError</code> if the key doesn't exist


| Param | Type |
| --- | --- |
| key | <code>string</code> | 

<a name="module_lib/collection--module.exports+deleteAt"></a>

#### module.exports.deleteAt(index) ⇒ <code>any</code>
Removes any value associated with the index

**Kind**: instance method of <code>[module.exports](#exp_module_lib/collection--module.exports)</code>  
**Returns**: <code>any</code> - the deleted value  
**Throws**:

- <code>RangeError</code> if the index doesn't exist


| Param | Type |
| --- | --- |
| index | <code>number</code> | 

<a name="module_lib/collection--module.exports+deleteKey"></a>

#### module.exports.deleteKey(key) ⇒ <code>any</code>
Removes any value associated with the key

**Kind**: instance method of <code>[module.exports](#exp_module_lib/collection--module.exports)</code>  
**Returns**: <code>any</code> - the deleted value  
**Throws**:

- <code>RangeError</code> if the key doesn't exist


| Param | Type |
| --- | --- |
| key | <code>string</code> | 

<a name="module_lib/collection--module.exports+hasKey"></a>

#### module.exports.hasKey(key) ⇒ <code>boolean</code>
**Kind**: instance method of <code>[module.exports](#exp_module_lib/collection--module.exports)</code>  
**Returns**: <code>boolean</code> - if the key exists  

| Param | Type |
| --- | --- |
| key | <code>string</code> | 

<a name="module_lib/collection--module.exports+set"></a>

#### module.exports.set(key, value) ⇒ <code>boolean</code>
Sets the value for the key in the object.

**Kind**: instance method of <code>[module.exports](#exp_module_lib/collection--module.exports)</code>  
**Returns**: <code>boolean</code> - false if the value already exists  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>string</code> | to use |
| value | <code>any</code> | to insert |

<a name="module_lib/collection--module.exports+add"></a>

#### module.exports.add(value) ⇒ <code>string</code> &#124; <code>boolean</code>
**Kind**: instance method of <code>[module.exports](#exp_module_lib/collection--module.exports)</code>  
**Returns**: <code>string</code> &#124; <code>boolean</code> - the key created for the value, or false if the value already existed  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>any</code> | to add to the collection |

