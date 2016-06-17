<a name="module_backend/database/models/task/chem"></a>

## backend/database/models/task/chem ⇐ <code>Task</code>
Shared properties for chemical tasks

**Extends:** <code>Task</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| product | <code>string</code> | used for this task |
| applicationRate | <code>number</code> | of the product |


* [backend/database/models/task/chem](#module_backend/database/models/task/chem) ⇐ <code>Task</code>
    * [exports.](#exp_module_backend/database/models/task/chem--exports.) ⇐ <code>ChemicalTask</code> ⏏
    * [exports.](#exp_module_backend/database/models/task/chem--exports.) ⇐ <code>ChemicalTask</code> ⏏

<a name="exp_module_backend/database/models/task/chem--exports."></a>

### exports. ⇐ <code>ChemicalTask</code> ⏏
Task for fertilizing a field

**Kind**: Exported class  
**Extends:** <code>ChemicalTask</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| plantLocation | <code>string</code> | i.e.: spot, broadcast |

<a name="exp_module_backend/database/models/task/chem--exports."></a>

### exports. ⇐ <code>ChemicalTask</code> ⏏
Task for pest control for a field

**Kind**: Exported class  
**Extends:** <code>ChemicalTask</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| waterToMixRatio | <code>Array.&lt;float&gt;</code> | where water:mix maps to [water, mix] |
| plantLocation | <code>string</code> | i.e.: foliar, root |
| entryInterval | <code>Object</code> |  |
| harvestInterval | <code>Object</code> |  |

