<a name="module_lib/money"></a>

# lib/money

* [lib/money](#module_lib/money)
    * [.default](#module_lib/money.default) ⇐ <code>Number</code>
        * [new Money(money, [options])](#new_module_lib/money.default_new)
        * [.dollars](#module_lib/money.default+dollars) : <code>number</code>
        * [.cents](#module_lib/money.default+cents) : <code>number</code>
        * [.toString([dollarSign])](#module_lib/money.default+toString) ⇒ <code>string</code>
        * [.toFloat()](#module_lib/money.default+toFloat)

<a name="module_lib/money.default"></a>

## lib/money.default ⇐ <code>Number</code>
Class used to represent money. Internally represents its value as an integer, to avoid float math issues

**Kind**: static class of <code>[lib/money](#module_lib/money)</code>  
**Extends:** <code>Number</code>  

* [.default](#module_lib/money.default) ⇐ <code>Number</code>
    * [new Money(money, [options])](#new_module_lib/money.default_new)
    * [.dollars](#module_lib/money.default+dollars) : <code>number</code>
    * [.cents](#module_lib/money.default+cents) : <code>number</code>
    * [.toString([dollarSign])](#module_lib/money.default+toString) ⇒ <code>string</code>
    * [.toFloat()](#module_lib/money.default+toFloat)

<a name="new_module_lib/money.default_new"></a>

### new Money(money, [options])

| Param | Type | Description |
| --- | --- | --- |
| money | <code>number</code> &#124; <code>Array.&lt;number&gt;</code> | if an array,  uses money[0] as dollars and money[1] as cents |
| [options] | <code>Object</code> |  |
| [options.convert] | <code>boolean</code> | if true, parse the money integer as cents instead of dollars. |
| [options.exactness] | <code>number</code> | lets you use cent values smaller than $0.01. |

<a name="module_lib/money.default+dollars"></a>

### default.dollars : <code>number</code>
**Kind**: instance property of <code>[default](#module_lib/money.default)</code>  
<a name="module_lib/money.default+cents"></a>

### default.cents : <code>number</code>
**Kind**: instance property of <code>[default](#module_lib/money.default)</code>  
<a name="module_lib/money.default+toString"></a>

### default.toString([dollarSign]) ⇒ <code>string</code>
Convert the money into a string

**Kind**: instance method of <code>[default](#module_lib/money.default)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [dollarSign] | <code>boolean</code> | <code>false</code> | if true, prepends a dollar sign to the string |

<a name="module_lib/money.default+toFloat"></a>

### default.toFloat()
Convert the money into a float instead of an integer

**Kind**: instance method of <code>[default](#module_lib/money.default)</code>  
