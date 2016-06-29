## Modules

<dl>
<dt><a href="#module_lib/calendar">lib/calendar</a></dt>
<dd></dd>
</dl>

## Constants

<dl>
<dt><a href="#fidelity">fidelity</a></dt>
<dd><p>Enum for date fidelity levels</p>
</dd>
<dt><a href="#long">long</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#short">short</a> : <code>Object</code></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#compare">compare(date1, date2, fidelity)</a> ⇒ <code>Object</code></dt>
<dd><p>Compares two dates and returns an object with boolean values</p>
</dd>
<dt><a href="#equal">equal(date1, date2)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if two dates are equal up to the given fidelity.
Higher fidelity will cause the dates to be checked in greater detail</p>
</dd>
<dt><a href="#sameHalf">sameHalf(date1, date2)</a> ⇒ <code>string</code></dt>
<dd><p>Checks if both dates are in the same half of a day in a 12-hour clock.
Only the time is considered; differences in the year/month/date are ignored</p>
</dd>
<dt><a href="#toTimeString">toTimeString(date, [amPm], [trailing], [twelve])</a> ⇒ <code>string</code></dt>
<dd><p>Used to render a time. You can either pass in a date object or pass in
a time string in format HHMM (such as 1300 for 13 o&#39;clock / 1 pm).</p>
</dd>
<dt><a href="#toDateString">toDateString(date, [showYear], [shortMonth])</a> ⇒ <code>string</code></dt>
<dd><p>Used to render a date. You can pass a Date object or an object with the 
correct properties.</p>
</dd>
</dl>

<a name="module_lib/calendar"></a>

## lib/calendar
<a name="fidelity"></a>

## fidelity
Enum for date fidelity levels

**Kind**: global constant  
<a name="long"></a>

## long : <code>Object</code>
**Kind**: global constant  
**Properties**

| Name | Type |
| --- | --- |
| months | <code>Array.&lt;string&gt;</code> | 
| weeks | <code>Array.&lt;string&gt;</code> | 

<a name="short"></a>

## short : <code>Object</code>
**Kind**: global constant  
**Properties**

| Name | Type |
| --- | --- |
| months | <code>Array.&lt;string&gt;</code> | 
| weeks | <code>Array.&lt;string&gt;</code> | 

<a name="compare"></a>

## compare(date1, date2, fidelity) ⇒ <code>Object</code>
Compares two dates and returns an object with boolean values

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| date1 | <code>Date</code> |  |
| date2 | <code>Date</code> |  |
| fidelity | <code>number</code> | how exact to check the dates |

<a name="equal"></a>

## equal(date1, date2) ⇒ <code>boolean</code>
Checks if two dates are equal up to the given fidelity.Higher fidelity will cause the dates to be checked in greater detail

**Kind**: global function  

| Param | Type |
| --- | --- |
| date1 | <code>Date</code> | 
| date2 | <code>Date</code> | 

<a name="sameHalf"></a>

## sameHalf(date1, date2) ⇒ <code>string</code>
Checks if both dates are in the same half of a day in a 12-hour clock.Only the time is considered; differences in the year/month/date are ignored

**Kind**: global function  
**Returns**: <code>string</code> - '' if false, or either 'AM' or 'PM'  

| Param | Type |
| --- | --- |
| date1 | <code>Date</code> | 
| date2 | <code>Date</code> | 

<a name="toTimeString"></a>

## toTimeString(date, [amPm], [trailing], [twelve]) ⇒ <code>string</code>
Used to render a time. You can either pass in a date object or pass ina time string in format HHMM (such as 1300 for 13 o'clock / 1 pm).

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| date | <code>Date</code> &#124; <code>string</code> |  | object or a string |
| [amPm] | <code>boolean</code> | <code>true</code> | set to false to prevent AM/PM from showing |
| [trailing] | <code>boolean</code> | <code>false</code> | set to false to truncate hours,  i.e.: 12:00 becomes 12 instead. |
| [twelve] | <code>boolean</code> | <code>true</code> | true to use 12 hours clock, false to use 24 |

<a name="toDateString"></a>

## toDateString(date, [showYear], [shortMonth]) ⇒ <code>string</code>
Used to render a date. You can pass a Date object or an object with the correct properties.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| date | <code>Date</code> &#124; <code>Object</code> |  | object or json object |
| date.date | <code>number</code> |  |  |
| date.month | <code>number</code> |  |  |
| date.year | <code>number</code> |  |  |
| [showYear] | <code>boolean</code> | <code>false</code> | wheter or not to display the year |
| [shortMonth] | <code>boolean</code> | <code>true</code> | wheter or not to shorten the month |

