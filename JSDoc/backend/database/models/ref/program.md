<a name="module_backend/database/models/ref/program"></a>

## backend/database/models/ref/program
Represents a program at the farm

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> |  |
| color | <code>Object</code> | used to represent this program in the interface |
| darkText | <code>boolean</code> | true if black text should be used instead  of white text. Should be auto-calculated based on the color. |
| linkedAccount | <code>string</code> |  |


* [backend/database/models/ref/program](#module_backend/database/models/ref/program)
    * [exports.](#exp_module_backend/database/models/ref/program--exports.) ⏏
        * [~link](#module_backend/database/models/ref/program--exports...link)
        * [~tasks](#module_backend/database/models/ref/program--exports...tasks)

<a name="exp_module_backend/database/models/ref/program--exports."></a>

### exports. ⏏
Helper table to join Programs with Tasks

**Kind**: Exported class  
<a name="module_backend/database/models/ref/program--exports...link"></a>

#### exports.~link
An Account linked to this program

**Kind**: inner property of <code>[exports.](#exp_module_backend/database/models/ref/program--exports.)</code>  
<a name="module_backend/database/models/ref/program--exports...tasks"></a>

#### exports.~tasks
Tasks and events classified under this program

**Kind**: inner property of <code>[exports.](#exp_module_backend/database/models/ref/program--exports.)</code>  
