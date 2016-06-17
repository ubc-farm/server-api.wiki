<a name="module_backend/database/models/task"></a>

## backend/database/models/task
Common attributes for tasks that other tables inherit.

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| time | <code>Array.&lt;Date&gt;</code> | tsrange representing the task time |
| hoursTaken | <code>Object</code> | interval showing how long the  task actually took. |
| locationId | <code>string</code> |  |


* [backend/database/models/task](#module_backend/database/models/task)
    * [~location](#module_backend/database/models/task..location)
    * [~program](#module_backend/database/models/task..program)
    * [~labour](#module_backend/database/models/task..labour)
    * [~equipment](#module_backend/database/models/task..equipment)

<a name="module_backend/database/models/task..location"></a>

### backend/database/models/task~location
Location for this task

**Kind**: inner property of <code>[backend/database/models/task](#module_backend/database/models/task)</code>  
<a name="module_backend/database/models/task..program"></a>

### backend/database/models/task~program
Programs that this task is linked to

**Kind**: inner property of <code>[backend/database/models/task](#module_backend/database/models/task)</code>  
<a name="module_backend/database/models/task..labour"></a>

### backend/database/models/task~labour
Employees assigned to this task

**Kind**: inner property of <code>[backend/database/models/task](#module_backend/database/models/task)</code>  
<a name="module_backend/database/models/task..equipment"></a>

### backend/database/models/task~equipment
Equipment used by this task

**Kind**: inner property of <code>[backend/database/models/task](#module_backend/database/models/task)</code>  
