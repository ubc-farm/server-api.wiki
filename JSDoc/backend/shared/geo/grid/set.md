<a name="module_shared/geo/grid/set"></a>

## shared/geo/grid/set
Equivalent to set, but with different equalitychecks so similar GridCells are checked properly


* [shared/geo/grid/set](#module_shared/geo/grid/set)
    * _instance_
        * [.add(value)](#module_shared/geo/grid/set+add) ⇒ <code>CellSet</code>
        * [.forceAdd(value)](#module_shared/geo/grid/set+forceAdd) ⇒ <code>CellSet</code>
        * [.delete(value)](#module_shared/geo/grid/set+delete) ⇒ <code>boolean</code>
        * [.has(value)](#module_shared/geo/grid/set+has) ⇒ <code>boolean</code>
        * [.keys()](#module_shared/geo/grid/set+keys)
    * _static_
        * [.equal(one, two)](#module_shared/geo/grid/set.equal) ⇒ <code>boolean</code>
        * [.toKey(value)](#module_shared/geo/grid/set.toKey) ⇒ <code>string</code>

<a name="module_shared/geo/grid/set+add"></a>

### shared/geo/grid/set.add(value) ⇒ <code>CellSet</code>
Equivalent to Set.add(). Adds an element tothe set if it isn't in there already.

**Kind**: instance method of <code>[shared/geo/grid/set](#module_shared/geo/grid/set)</code>  
**Returns**: <code>CellSet</code> - this set  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Geometry</code> | item to add |

<a name="module_shared/geo/grid/set+forceAdd"></a>

### shared/geo/grid/set.forceAdd(value) ⇒ <code>CellSet</code>
Adds without double-checking that an item isn't in the set.Useful if you already checked Set.has() beforehand.

**Kind**: instance method of <code>[shared/geo/grid/set](#module_shared/geo/grid/set)</code>  
**Returns**: <code>CellSet</code> - this set  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Geometry</code> | item to add |

<a name="module_shared/geo/grid/set+delete"></a>

### shared/geo/grid/set.delete(value) ⇒ <code>boolean</code>
Equivalent to Set.delete(). Removes a valuefrom the set.

**Kind**: instance method of <code>[shared/geo/grid/set](#module_shared/geo/grid/set)</code>  
**Returns**: <code>boolean</code> - true if the item was deleted and in the set  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Geometry</code> | item to delete |

<a name="module_shared/geo/grid/set+has"></a>

### shared/geo/grid/set.has(value) ⇒ <code>boolean</code>
Equivalent to Set.has(). Checks if a value isin the set.

**Kind**: instance method of <code>[shared/geo/grid/set](#module_shared/geo/grid/set)</code>  
**Returns**: <code>boolean</code> - value in the set?  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>Geometry</code> | item to check |

<a name="module_shared/geo/grid/set+keys"></a>

### shared/geo/grid/set.keys()
Equivalent to Set.keys(), which returnsvalues rather than keys.

**Kind**: instance method of <code>[shared/geo/grid/set](#module_shared/geo/grid/set)</code>  
<a name="module_shared/geo/grid/set.equal"></a>

### shared/geo/grid/set.equal(one, two) ⇒ <code>boolean</code>
Function used to check equality.Can be redefined later if needed.

**Kind**: static method of <code>[shared/geo/grid/set](#module_shared/geo/grid/set)</code>  
**Returns**: <code>boolean</code> - are they equal?  

| Param | Type |
| --- | --- |
| one | <code>Geometry</code> | 
| two | <code>Geometry</code> | 

<a name="module_shared/geo/grid/set.toKey"></a>

### shared/geo/grid/set.toKey(value) ⇒ <code>string</code>
Converts object into a string key

**Kind**: static method of <code>[shared/geo/grid/set](#module_shared/geo/grid/set)</code>  
**Returns**: <code>string</code> - key  

| Param | Type |
| --- | --- |
| value | <code>Geometry</code> | 

