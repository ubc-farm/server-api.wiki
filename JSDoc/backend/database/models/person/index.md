<a name="module_backend/database/models/person"></a>

## backend/database/models/person
Used to represent a person or company, such as employees and customers. Canbe linked to a user account.

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> |  |
| role | <code>string</code> | of the person |
| email | <code>string</code> | email address |
| phoneNumber | <code>string</code> |  |
| addressMailing | <code>Object</code> | following addressSchema |
| addressPhysical | <code>Object</code> | following addressSchema |

<a name="module_backend/database/models/person..addressSchema"></a>

### backend/database/models/person~addressSchema
Schema for objects used to represent an address.

**Kind**: inner constant of <code>[backend/database/models/person](#module_backend/database/models/person)</code>  
