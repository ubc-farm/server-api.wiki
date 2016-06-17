<a name="module_backend/database/models/ref/item"></a>

## backend/database/models/ref/item
Stores data about a type of item, such as its worth. More specific data,like the quantity and storage location, is found in the Equipment table.Items are meant to be reference information about any type of item ratherthan a specific tractor or single apple.

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> |  |
| sku | <code>string</code> |  |
| barcode | <code>string</code> |  |
| supplierId | <code>string</code> | id of the supplier of this item |
| lifespan | <code>Object</code> | interval representing lifespan |
| value | <code>number</code> | monentary value |
| salvageValue | <code>number</code> |  |


* [backend/database/models/ref/item](#module_backend/database/models/ref/item)
    * [~supplier](#module_backend/database/models/ref/item..supplier)
    * [~equipment](#module_backend/database/models/ref/item..equipment)

<a name="module_backend/database/models/ref/item..supplier"></a>

### backend/database/models/ref/item~supplier
Info about the supplier

**Kind**: inner property of <code>[backend/database/models/ref/item](#module_backend/database/models/ref/item)</code>  
<a name="module_backend/database/models/ref/item..equipment"></a>

### backend/database/models/ref/item~equipment
Equipment instances of this Item

**Kind**: inner property of <code>[backend/database/models/ref/item](#module_backend/database/models/ref/item)</code>  
