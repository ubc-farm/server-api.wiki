<a name="module_g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9"></a>

## g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9
Functions for serializing PostgreSQL geometry

**See**: https://www.postgresql.org/docs/9.5/static/datatype-geometric.html  

* [g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9](#module_g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9)
    * [.point(value)](#module_g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9.point) ⇒ <code>string</code>
    * [.path(value, [open])](#module_g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9.path) ⇒ <code>string</code>
    * [.circle(value)](#module_g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9.circle) ⇒ <code>Object</code>

<a name="module_g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9.point"></a>

### g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9.point(value) ⇒ <code>string</code>
Serializes a PostgreSQL point from a float array.

**Kind**: static method of <code>[g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9](#module_g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9)</code>  
**Returns**: <code>string</code> - point in format ( x , y )  

| Param | Type |
| --- | --- |
| value | <code>Array.&lt;float&gt;</code> | 

<a name="module_g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9.path"></a>

### g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9.path(value, [open]) ⇒ <code>string</code>
Serializes a PostgreSQL path from a point array.

**Kind**: static method of <code>[g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9](#module_g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9)</code>  
**Returns**: <code>string</code> - path in format ( ( x1 , y1 ) , ... , ( xn , yn ) )  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| value | <code>Array.&lt;float&gt;</code> |  |  |
| [open] | <code>boolean</code> | <code>false</code> | is the path open? |
| value.open | <code>boolean</code> |  | sets open to true if this property exists |

<a name="module_g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9.circle"></a>

### g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9.circle(value) ⇒ <code>Object</code>
Serializes a PostgreSQL circle from an object

**Kind**: static method of <code>[g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9](#module_g1ieysuq068d5q0qgyak2zkt9mp0wfsfvtoedhq5p7pkfbt9)</code>  
**Returns**: <code>Object</code> - circle in format < ( x , y ) , r >  

| Param | Type |
| --- | --- |
| value | <code>string</code> | 

