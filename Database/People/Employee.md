# Employee
Inherits from person, contains extra timetable data for employees

Type | Column | Description
---- | ------ | -----------
[`Person`](Person.md) | **person_id** | person data
`boolean` | full_or_part | true for full-time, false for part-time
`boolean[]` | days_avaliable | 7-length array corresponding to days of week
`money` | hourly_pay |
`date[]` | holiday_days |
`date[]` | sick_days |
`date[]` | paid_leave_days |
`interval` | in_lieu_hours | amount of overtime hours
`tsrange[]` | medical_app_hours | scheduled medical leave time