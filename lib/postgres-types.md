## Modules

<dl>
<dt><a href="#module_lib/postgres-types">lib/postgres-types</a></dt>
<dd></dd>
<dt><a href="#module_backend/database/pg-types/oid">backend/database/pg-types/oid</a></dt>
<dd><p>List of OID values used by PostgreSQL for its data types.</p>
</dd>
<dt><a href="#module_backend/database/pg-types/parse/geometric">backend/database/pg-types/parse/geometric</a></dt>
<dd><p>Functions for parsing PostgreSQL geometry</p>
</dd>
<dt><a href="#module_backend/database/pg-types/parse/datetime">backend/database/pg-types/parse/datetime</a></dt>
<dd><p>Functions for parsing PostgreSQL datetime</p>
</dd>
</dl>

<a name="module_lib/postgres-types"></a>

## lib/postgres-types
<a name="module_backend/database/pg-types/oid"></a>

## backend/database/pg-types/oid
List of OID values used by PostgreSQL for its data types.

**See**

- https://www.postgresql.org/docs/9.4/static/datatype.html
- https://godoc.org/github.com/lib/pq/oid

<a name="module_backend/database/pg-types/parse/geometric"></a>

## backend/database/pg-types/parse/geometric
Functions for parsing PostgreSQL geometry

**See**: https://www.postgresql.org/docs/9.5/static/datatype-geometric.html  

* [backend/database/pg-types/parse/geometric](#module_backend/database/pg-types/parse/geometric)
    * [~point(value)](#module_backend/database/pg-types/parse/geometric..point) ⇒ <code>Array.&lt;float&gt;</code>
    * [~path(value)](#module_backend/database/pg-types/parse/geometric..path) ⇒ <code>Array.&lt;Array.&lt;float&gt;&gt;</code>
    * [~circle(value)](#module_backend/database/pg-types/parse/geometric..circle) ⇒ <code>Object</code>

<a name="module_backend/database/pg-types/parse/geometric..point"></a>

### backend/database/pg-types/parse/geometric~point(value) ⇒ <code>Array.&lt;float&gt;</code>
Converts a PostgreSQL point to a float array.

**Kind**: inner method of <code>[backend/database/pg-types/parse/geometric](#module_backend/database/pg-types/parse/geometric)</code>  
**Returns**: <code>Array.&lt;float&gt;</code> - point in format [x, y]  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | point in format ( x , y ) |

<a name="module_backend/database/pg-types/parse/geometric..path"></a>

### backend/database/pg-types/parse/geometric~path(value) ⇒ <code>Array.&lt;Array.&lt;float&gt;&gt;</code>
Converts a PostgreSQL path to a point array.

**Kind**: inner method of <code>[backend/database/pg-types/parse/geometric](#module_backend/database/pg-types/parse/geometric)</code>  
**Returns**: <code>Array.&lt;Array.&lt;float&gt;&gt;</code> - path in format [[x1, y1], [xn, yn]]. Result will have property open if the path is open.  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | path in format ( ( x1 , y1 ) , ... , ( xn , yn ) ) |

<a name="module_backend/database/pg-types/parse/geometric..circle"></a>

### backend/database/pg-types/parse/geometric~circle(value) ⇒ <code>Object</code>
Converts a PostgreSQL circle to an object

**Kind**: inner method of <code>[backend/database/pg-types/parse/geometric](#module_backend/database/pg-types/parse/geometric)</code>  
**Returns**: <code>Object</code> - where center is a point and radius is a float  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | circle in format < ( x , y ) , r > |

<a name="module_backend/database/pg-types/parse/datetime"></a>

## backend/database/pg-types/parse/datetime
Functions for parsing PostgreSQL datetime

**See**: https://www.postgresql.org/docs/9.5/static/datatype-datetime.html  

* [backend/database/pg-types/parse/datetime](#module_backend/database/pg-types/parse/datetime)
    * [~timestamp(value)](#module_backend/database/pg-types/parse/datetime..timestamp) ⇒ <code>Date</code>
    * [~time(value)](#module_backend/database/pg-types/parse/datetime..time) ⇒ <code>Date</code>
    * [~interval(value)](#module_backend/database/pg-types/parse/datetime..interval) ⇒ <code>Object</code>

<a name="module_backend/database/pg-types/parse/datetime..timestamp"></a>

### backend/database/pg-types/parse/datetime~timestamp(value) ⇒ <code>Date</code>
Parses an ISO timestamp

**Kind**: inner method of <code>[backend/database/pg-types/parse/datetime](#module_backend/database/pg-types/parse/datetime)</code>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | an ISO timestamp |

<a name="module_backend/database/pg-types/parse/datetime..time"></a>

### backend/database/pg-types/parse/datetime~time(value) ⇒ <code>Date</code>
Parses an ISO time timestamp, and sets the date to epoch.

**Kind**: inner method of <code>[backend/database/pg-types/parse/datetime](#module_backend/database/pg-types/parse/datetime)</code>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | an ISO timestamp in the format 00:00:00 |

<a name="module_backend/database/pg-types/parse/datetime..interval"></a>

### backend/database/pg-types/parse/datetime~interval(value) ⇒ <code>Object</code>
Parses a PostgreSQL interval and returns and object describing theinterval.

**Kind**: inner method of <code>[backend/database/pg-types/parse/datetime](#module_backend/database/pg-types/parse/datetime)</code>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | Interval in the postgres format. |

