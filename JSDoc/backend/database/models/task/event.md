<a name="module_backend/database/models/task/event"></a>

## backend/database/models/task/event ⇐ <code>Task</code>
Represents an event held at the farm

**Extends:** <code>Task</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| type | <code>string</code> |  |
| name | <code>string</code> | of the event |
| estimatedAttendeeAmount | <code>number</code> |  |
| targetAgeGroup | <code>Array.&lt;number&gt;</code> | int4range |
| ticketId | <code>string</code> | id for sale data for tickets to this event |
| contactId | <code>string</code> | id for the person to contact for this event |


* [backend/database/models/task/event](#module_backend/database/models/task/event) ⇐ <code>Task</code>
    * [~ticket](#module_backend/database/models/task/event..ticket)
    * [~contact](#module_backend/database/models/task/event..contact)

<a name="module_backend/database/models/task/event..ticket"></a>

### backend/database/models/task/event~ticket
Contains ticket sale data for this event

**Kind**: inner property of <code>[backend/database/models/task/event](#module_backend/database/models/task/event)</code>  
<a name="module_backend/database/models/task/event..contact"></a>

### backend/database/models/task/event~contact
Represents a person to contact about this event

**Kind**: inner property of <code>[backend/database/models/task/event](#module_backend/database/models/task/event)</code>  
