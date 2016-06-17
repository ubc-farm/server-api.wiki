<a name="module_shared/calendar/datetime"></a>

## shared/calendar/datetime

* [shared/calendar/datetime](#module_shared/calendar/datetime)
    * [.timeString(date, [amPm], [trailing], [twelve])](#module_shared/calendar/datetime.timeString) ⇒ <code>string</code>
    * [.dateString(date, [showYear], [shortMonth])](#module_shared/calendar/datetime.dateString) ⇒ <code>string</code>

<a name="module_shared/calendar/datetime.timeString"></a>

### shared/calendar/datetime.timeString(date, [amPm], [trailing], [twelve]) ⇒ <code>string</code>
Used to render a time. You can either pass in a date object or pass ina time string in format HHMM (such as 1300 for 13 o'clock / 1 pm).

**Kind**: static method of <code>[shared/calendar/datetime](#module_shared/calendar/datetime)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| date | <code>Date</code> &#124; <code>string</code> |  | object or a string |
| [amPm] | <code>boolean</code> | <code>true</code> | set to false to prevent AM/PM from showing |
| [trailing] | <code>boolean</code> | <code>false</code> | set to false to truncate hours,  i.e.: 12:00 becomes 12 instead. |
| [twelve] | <code>boolean</code> | <code>true</code> | true to use 12 hours clock, false to use 24 |

<a name="module_shared/calendar/datetime.dateString"></a>

### shared/calendar/datetime.dateString(date, [showYear], [shortMonth]) ⇒ <code>string</code>
Used to render a date. You can pass a Date object or an object with the correct properties.

**Kind**: static method of <code>[shared/calendar/datetime](#module_shared/calendar/datetime)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| date | <code>Date</code> &#124; <code>Object</code> |  | object or json object |
| date.date | <code>number</code> |  |  |
| date.month | <code>number</code> |  |  |
| date.year | <code>number</code> |  |  |
| [showYear] | <code>boolean</code> | <code>false</code> | wheter or not to display the year |
| [shortMonth] | <code>boolean</code> | <code>true</code> | wheter or not to shorten the month |

