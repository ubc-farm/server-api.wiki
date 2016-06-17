<a name="module_backend/database/models/equipment"></a>

## backend/database/models/equipment
Represents an item in the inventory, with fields like the amount stored and its location. While the table is named Equipment, this can also representother stored items like harvested crops or seeds.

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| product | <code>string</code> | the type of item this equipment is |
| location | <code>string</code> | where this equipment is stored |
| quantity | <code>number</code> |  |
| purchaseDate | <code>Date</code> | may be populated by purchase (Sale) info |
| description | <code>string</code> |  |


* [backend/database/models/equipment](#module_backend/database/models/equipment)
    * [exports.](#exp_module_backend/database/models/equipment--exports.) ⏏
        * [~sales](#module_backend/database/models/equipment--exports...sales)
        * [~tasks](#module_backend/database/models/equipment--exports...tasks)
        * [~loc](#module_backend/database/models/equipment--exports...loc)
        * [~item](#module_backend/database/models/equipment--exports...item)

<a name="exp_module_backend/database/models/equipment--exports."></a>

### exports. ⏏
A helper table for joining equipment to some usage

**Kind**: Exported class  
<a name="module_backend/database/models/equipment--exports...sales"></a>

#### exports.~sales
Sale data related to this equipment

**Kind**: inner property of <code>[exports.](#exp_module_backend/database/models/equipment--exports.)</code>  
<a name="module_backend/database/models/equipment--exports...tasks"></a>

#### exports.~tasks
Tasks this equipment is being used for

**Kind**: inner property of <code>[exports.](#exp_module_backend/database/models/equipment--exports.)</code>  
<a name="module_backend/database/models/equipment--exports...loc"></a>

#### exports.~loc
The location where this equipment is stored

**Kind**: inner property of <code>[exports.](#exp_module_backend/database/models/equipment--exports.)</code>  
<a name="module_backend/database/models/equipment--exports...item"></a>

#### exports.~item
The type of item this equipment is

**Kind**: inner property of <code>[exports.](#exp_module_backend/database/models/equipment--exports.)</code>  
