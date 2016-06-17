<a name="module_sd9vvwgq9y97csh5hp06bt9irqoh9nzfgw8pfqi4rvs1nhfr"></a>

## sd9vvwgq9y97csh5hp06bt9irqoh9nzfgw8pfqi4rvs1nhfr
Functions for parsing PostgreSQL datetime

**See**: https://www.postgresql.org/docs/9.5/static/rangetypes.html  
<a name="exp_module_sd9vvwgq9y97csh5hp06bt9irqoh9nzfgw8pfqi4rvs1nhfr--module.exports"></a>

### module.exports(value, parser) ⇒ <code>Array</code> ⏏
Parses a range into its lower and upper bounds, then uses parser to parse those bound values. If a bound is empty, it returns as null.

**Kind**: Exported function  
**Returns**: <code>Array</code> - range in the format [lower-bound, upper-bound].  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | range string from postgresql |
| parser | <code>function</code> | function to use on each bound |

