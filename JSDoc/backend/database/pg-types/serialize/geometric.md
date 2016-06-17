<a name="module_backend/database/pg-types/serialize/geometric"></a>

## backend/database/pg-types/serialize/geometric
Functions for serializing PostgreSQL geometry

**See**: https://www.postgresql.org/docs/9.5/static/datatype-geometric.html  

* [backend/database/pg-types/serialize/geometric](#module_backend/database/pg-types/serialize/geometric)
    * [.point(value)](#module_backend/database/pg-types/serialize/geometric.point) ⇒ <code>string</code>
    * [.path(value, [open])](#module_backend/database/pg-types/serialize/geometric.path) ⇒ <code>string</code>
    * [.circle(value)](#module_backend/database/pg-types/serialize/geometric.circle) ⇒ <code>Object</code>

<a name="module_backend/database/pg-types/serialize/geometric.point"></a>

### backend/database/pg-types/serialize/geometric.point(value) ⇒ <code>string</code>
Serializes a PostgreSQL point from a float array.

**Kind**: static method of <code>[backend/database/pg-types/serialize/geometric](#module_backend/database/pg-types/serialize/geometric)</code>  
**Returns**: <code>string</code> - point in format ( x , y )  

| Param | Type |
| --- | --- |
| value | <code>Array.&lt;float&gt;</code> | 

<a name="module_backend/database/pg-types/serialize/geometric.path"></a>

### backend/database/pg-types/serialize/geometric.path(value, [open]) ⇒ <code>string</code>
Serializes a PostgreSQL path from a point array.

**Kind**: static method of <code>[backend/database/pg-types/serialize/geometric](#module_backend/database/pg-types/serialize/geometric)</code>  
**Returns**: <code>string</code> - path in format ( ( x1 , y1 ) , ... , ( xn , yn ) )  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| value | <code>Array.&lt;float&gt;</code> |  |  |
| [open] | <code>boolean</code> | <code>false</code> | is the path open? |
| value.open | <code>boolean</code> |  | sets open to true if this property exists |

<a name="module_backend/database/pg-types/serialize/geometric.circle"></a>

### backend/database/pg-types/serialize/geometric.circle(value) ⇒ <code>Object</code>
Serializes a PostgreSQL circle from an object

**Kind**: static method of <code>[backend/database/pg-types/serialize/geometric](#module_backend/database/pg-types/serialize/geometric)</code>  
**Returns**: <code>Object</code> - circle in format < ( x , y ) , r >  

| Param | Type |
| --- | --- |
| value | <code>string</code> | 

