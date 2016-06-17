<a name="module_backend/database/pg-types/parse/datetime"></a>

## backend/database/pg-types/parse/datetime
Functions for parsing PostgreSQL datetime

**See**: https://www.postgresql.org/docs/9.5/static/datatype-datetime.html  

* [backend/database/pg-types/parse/datetime](#module_backend/database/pg-types/parse/datetime)
    * [.timestamp(value)](#module_backend/database/pg-types/parse/datetime.timestamp) ⇒ <code>Date</code>
    * [.time(value)](#module_backend/database/pg-types/parse/datetime.time) ⇒ <code>Date</code>
    * [.interval(value)](#module_backend/database/pg-types/parse/datetime.interval) ⇒ <code>Object</code>

<a name="module_backend/database/pg-types/parse/datetime.timestamp"></a>

### backend/database/pg-types/parse/datetime.timestamp(value) ⇒ <code>Date</code>
Parses an ISO timestamp

**Kind**: static method of <code>[backend/database/pg-types/parse/datetime](#module_backend/database/pg-types/parse/datetime)</code>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | an ISO timestamp |

<a name="module_backend/database/pg-types/parse/datetime.time"></a>

### backend/database/pg-types/parse/datetime.time(value) ⇒ <code>Date</code>
Parses an ISO time timestamp, and sets the date to epoch.

**Kind**: static method of <code>[backend/database/pg-types/parse/datetime](#module_backend/database/pg-types/parse/datetime)</code>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | an ISO timestamp in the format 00:00:00 |

<a name="module_backend/database/pg-types/parse/datetime.interval"></a>

### backend/database/pg-types/parse/datetime.interval(value) ⇒ <code>Object</code>
Parses a PostgreSQL interval and returns and object describing theinterval.

**Kind**: static method of <code>[backend/database/pg-types/parse/datetime](#module_backend/database/pg-types/parse/datetime)</code>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | Interval in the postgres format. |

