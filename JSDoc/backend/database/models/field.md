<a name="module_backend/database/models/field"></a>

## backend/database/models/field
Represents a field or sub-field in the farm with crops. If parentField is specified, the field is a sub-field.

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| path | <code>Array.&lt;Array.&lt;float&gt;&gt;</code> | [x,y] coordinates of the field's path |
| gridWidths | <code>Array.&lt;float&gt;</code> |  |
| gridHeights | <code>Array.&lt;float&gt;</code> |  |
| parent | <code>string</code> | field id |


* [backend/database/models/field](#module_backend/database/models/field)
    * [exports.](#exp_module_backend/database/models/field--exports.) ⏏
        * [~crops](#module_backend/database/models/field--exports...crops)
        * [~parentField](#module_backend/database/models/field--exports...parentField)
        * [~childFields](#module_backend/database/models/field--exports...childFields)
        * [~variety](#module_backend/database/models/field--exports...variety)
        * [~field](#module_backend/database/models/field--exports...field)
        * [~scouting](#module_backend/database/models/field--exports...scouting)

<a name="exp_module_backend/database/models/field--exports."></a>

### exports. ⏏
Data for a crop growing in a field, including the type of plant it it andhistorical data like scouting.

**Kind**: Exported class  
**Proeprty**: <code>Date</code> [expectedHarvest]  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | of plant growing in this field. |
| fieldId | <code>string</code> | of the field this crop grows in |
| quantity | <code>number</code> | of this crop growing in the field |
| predictedNutrientReq | <code>string</code> | predicted nutrient requirements |

<a name="module_backend/database/models/field--exports...crops"></a>

#### exports.~crops
Crops growing in this field

**Kind**: inner property of <code>[exports.](#exp_module_backend/database/models/field--exports.)</code>  
<a name="module_backend/database/models/field--exports...parentField"></a>

#### exports.~parentField
The containing field, if applicable

**Kind**: inner property of <code>[exports.](#exp_module_backend/database/models/field--exports.)</code>  
<a name="module_backend/database/models/field--exports...childFields"></a>

#### exports.~childFields
Fields within this one, if applicable

**Kind**: inner property of <code>[exports.](#exp_module_backend/database/models/field--exports.)</code>  
<a name="module_backend/database/models/field--exports...variety"></a>

#### exports.~variety
The type of plant

**Kind**: inner property of <code>[exports.](#exp_module_backend/database/models/field--exports.)</code>  
<a name="module_backend/database/models/field--exports...field"></a>

#### exports.~field
The field this crop grows in

**Kind**: inner property of <code>[exports.](#exp_module_backend/database/models/field--exports.)</code>  
<a name="module_backend/database/models/field--exports...scouting"></a>

#### exports.~scouting
Scouting logs

**Kind**: inner property of <code>[exports.](#exp_module_backend/database/models/field--exports.)</code>  
