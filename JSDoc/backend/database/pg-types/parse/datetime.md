<a name="module_eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi"></a>

## eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi
Functions for parsing PostgreSQL datetime

**See**: https://www.postgresql.org/docs/9.5/static/datatype-datetime.html  

* [eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi](#module_eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi)
    * [.timestamp(value)](#module_eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi.timestamp) ⇒ <code>Date</code>
    * [.time(value)](#module_eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi.time) ⇒ <code>Date</code>
    * [.interval(value)](#module_eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi.interval) ⇒ <code>Object</code>

<a name="module_eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi.timestamp"></a>

### eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi.timestamp(value) ⇒ <code>Date</code>
Parses an ISO timestamp

**Kind**: static method of <code>[eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi](#module_eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi)</code>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | an ISO timestamp |

<a name="module_eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi.time"></a>

### eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi.time(value) ⇒ <code>Date</code>
Parses an ISO time timestamp, and sets the date to epoch.

**Kind**: static method of <code>[eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi](#module_eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi)</code>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | an ISO timestamp in the format 00:00:00 |

<a name="module_eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi.interval"></a>

### eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi.interval(value) ⇒ <code>Object</code>
Parses a PostgreSQL interval and returns and object describing theinterval.

**Kind**: static method of <code>[eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi](#module_eds2u75tsi8lg9ggcauc45z5miua7pw8nbkyitrm27g44pldi)</code>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | Interval in the postgres format. |

