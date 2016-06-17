<a name="module_lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9"></a>

## lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9
Functions for parsing PostgreSQL geometry

**See**: https://www.postgresql.org/docs/9.5/static/datatype-geometric.html  

* [lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9](#module_lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9)
    * [.point(value)](#module_lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9.point) ⇒ <code>Array.&lt;float&gt;</code>
    * [.path(value)](#module_lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9.path) ⇒ <code>Array.&lt;Array.&lt;float&gt;&gt;</code>
    * [.circle(value)](#module_lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9.circle) ⇒ <code>Object</code>

<a name="module_lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9.point"></a>

### lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9.point(value) ⇒ <code>Array.&lt;float&gt;</code>
Converts a PostgreSQL point to a float array.

**Kind**: static method of <code>[lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9](#module_lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9)</code>  
**Returns**: <code>Array.&lt;float&gt;</code> - point in format [x, y]  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | point in format ( x , y ) |

<a name="module_lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9.path"></a>

### lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9.path(value) ⇒ <code>Array.&lt;Array.&lt;float&gt;&gt;</code>
Converts a PostgreSQL path to a point array.

**Kind**: static method of <code>[lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9](#module_lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9)</code>  
**Returns**: <code>Array.&lt;Array.&lt;float&gt;&gt;</code> - path in format [[x1, y1], [xn, yn]]. Result will have property open if the path is open.  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | path in format ( ( x1 , y1 ) , ... , ( xn , yn ) ) |

<a name="module_lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9.circle"></a>

### lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9.circle(value) ⇒ <code>Object</code>
Converts a PostgreSQL circle to an object

**Kind**: static method of <code>[lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9](#module_lc249xbh8eqinpzulyirizfrh2yovhy2zddouwhbufw53ik9)</code>  
**Returns**: <code>Object</code> - where center is a point and radius is a float  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | circle in format < ( x , y ) , r > |

