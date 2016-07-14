<a name="module_lib/calendar"></a>

# lib/calendar

* [lib/calendar](#module_lib/calendar)
    * [~long](#module_lib/calendar..long) : <code>Object</code>
    * [~short](#module_lib/calendar..short) : <code>Object</code>
    * [~f](#module_lib/calendar..f)
    * [~calendarArray(value)](#module_lib/calendar..calendarArray) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
    * [~toTimeString(date, [amPm], [trailing], [twelve])](#module_lib/calendar..toTimeString) ⇒ <code>string</code>
    * [~toDateString(date, [showYear], [shortMonth])](#module_lib/calendar..toDateString) ⇒ <code>string</code>
    * [~comparinator(date1, date2, max)](#module_lib/calendar..comparinator) ⇒ <code>Generator.&lt;(boolean\|Object)&gt;</code>
    * [~compare(date1, date2, fidelity)](#module_lib/calendar..compare) ⇒ <code>Object</code>
    * [~equal(date1, date2)](#module_lib/calendar..equal) ⇒ <code>boolean</code>
    * [~sameHalf(date1, date2)](#module_lib/calendar..sameHalf) ⇒ <code>string</code>
    * [~RangeString(start, end, [opts])](#module_lib/calendar..RangeString) ⇒ <code>Object</code>

<a name="module_lib/calendar..long"></a>

## lib/calendar~long : <code>Object</code>
**Kind**: inner constant of <code>[lib/calendar](#module_lib/calendar)</code>  
**Properties**

| Name | Type |
| --- | --- |
| months | <code>Array.&lt;string&gt;</code> | 
| weeks | <code>Array.&lt;string&gt;</code> | 

<a name="module_lib/calendar..short"></a>

## lib/calendar~short : <code>Object</code>
**Kind**: inner constant of <code>[lib/calendar](#module_lib/calendar)</code>  
**Properties**

| Name | Type |
| --- | --- |
| months | <code>Array.&lt;string&gt;</code> | 
| weeks | <code>Array.&lt;string&gt;</code> | 

<a name="module_lib/calendar..f"></a>

## lib/calendar~f
Enum for date fidelity levels

**Kind**: inner constant of <code>[lib/calendar](#module_lib/calendar)</code>  
**Properties**

| Name | Default |
| --- | --- |
| YEAR | <code>1</code> | 
| MONTH | <code>2</code> | 
| DAY | <code>3</code> | 
| HOUR | <code>4</code> | 
| MINUTE | <code>5</code> | 
| SECOND | <code>6</code> | 
| MILLISECOND | <code>7</code> | 

<a name="module_lib/calendar..calendarArray"></a>

## lib/calendar~calendarArray(value) ⇒ <code>Array.&lt;Array.&lt;number&gt;&gt;</code>
Creates a 2D array of the given month

**Kind**: inner method of <code>[lib/calendar](#module_lib/calendar)</code>  
**Returns**: <code>Array.&lt;Array.&lt;number&gt;&gt;</code> - 2D array resembling calendar  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>integer</code> | date expressed in milliseconds |

<a name="module_lib/calendar..toTimeString"></a>

## lib/calendar~toTimeString(date, [amPm], [trailing], [twelve]) ⇒ <code>string</code>
Used to render a time. You can either pass in a date object or pass ina time string in format HHMM (such as 1300 for 13 o'clock / 1 pm).

**Kind**: inner method of <code>[lib/calendar](#module_lib/calendar)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| date | <code>Date</code> &#124; <code>string</code> |  | object or a string |
| [amPm] | <code>boolean</code> | <code>true</code> | set to false to prevent AM/PM from showing |
| [trailing] | <code>boolean</code> | <code>false</code> | set to false to truncate hours,  i.e.: 12:00 becomes 12 instead. |
| [twelve] | <code>boolean</code> | <code>true</code> | true to use 12 hours clock, false to use 24 |

<a name="module_lib/calendar..toDateString"></a>

## lib/calendar~toDateString(date, [showYear], [shortMonth]) ⇒ <code>string</code>
Used to render a date. You can pass a Date object or an object with the correct properties.

**Kind**: inner method of <code>[lib/calendar](#module_lib/calendar)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| date | <code>Date</code> &#124; <code>Object</code> |  | object or json object |
| date.date | <code>number</code> |  |  |
| date.month | <code>number</code> |  |  |
| date.year | <code>number</code> |  |  |
| [showYear] | <code>boolean</code> | <code>false</code> | wheter or not to display the year |
| [shortMonth] | <code>boolean</code> | <code>true</code> | wheter or not to shorten the month |

<a name="module_lib/calendar..comparinator"></a>

## lib/calendar~comparinator(date1, date2, max) ⇒ <code>Generator.&lt;(boolean\|Object)&gt;</code>
Compares two dates at higher and higher fidelities.

**Kind**: inner method of <code>[lib/calendar](#module_lib/calendar)</code>  
**Returns**: <code>Generator.&lt;(boolean\|Object)&gt;</code> - returns an object when .return is called  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| date1 | <code>Date</code> |  |  |
| date2 | <code>Date</code> |  |  |
| max | <code>number</code> | <code>7</code> | how exact to check the dates |

<a name="module_lib/calendar..compare"></a>

## lib/calendar~compare(date1, date2, fidelity) ⇒ <code>Object</code>
Compares two dates and returns an object with boolean values

**Kind**: inner method of <code>[lib/calendar](#module_lib/calendar)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| date1 | <code>Date</code> |  |  |
| date2 | <code>Date</code> |  |  |
| fidelity | <code>number</code> | <code>3</code> | how exact to check the dates |

<a name="module_lib/calendar..equal"></a>

## lib/calendar~equal(date1, date2) ⇒ <code>boolean</code>
Checks if two dates are equal up to the given fidelity.Higher fidelity will cause the dates to be checked in greater detail

**Kind**: inner method of <code>[lib/calendar](#module_lib/calendar)</code>  

| Param | Type |
| --- | --- |
| date1 | <code>Date</code> | 
| date2 | <code>Date</code> | 

<a name="module_lib/calendar..sameHalf"></a>

## lib/calendar~sameHalf(date1, date2) ⇒ <code>string</code>
Checks if both dates are in the same half of a day in a 12-hour clock.Only the time is considered; differences in the year/month/date are ignored

**Kind**: inner method of <code>[lib/calendar](#module_lib/calendar)</code>  
**Returns**: <code>string</code> - '' if false, or either 'AM' or 'PM'  

| Param | Type |
| --- | --- |
| date1 | <code>Date</code> | 
| date2 | <code>Date</code> | 

<a name="module_lib/calendar..RangeString"></a>

## lib/calendar~RangeString(start, end, [opts]) ⇒ <code>Object</code>
Returns a string representing a human-readable time

**Kind**: inner method of <code>[lib/calendar](#module_lib/calendar)</code>  

| Param | Type |
| --- | --- |
| start | <code>Date</code> | 
| end | <code>Date</code> | 
| [opts] | <code>Object</code> | 
| [opts.forceDate] | <code>boolean</code> | 
| [opts.twelveHour] | <code>boolean</code> | 

