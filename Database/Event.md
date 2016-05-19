# Event
An event

Type | Column | Description
---- | ------ | -----------
`serial` | **event_id** | id of example
`text` | event_name | name of event
`varchar` | event_type | (tour/kids summer school/etc)
`integer` | attendee_number |
`int4range` | age_group |
`tsrange` | event_time | time where the event occurs
`tsvector` | keywords | maybe change to text array 
[`Location`](Location) | event_location |
[`Program`](Program) | event_program | program category
[`Sale`](Sale) | ticket | selling data (use quantity to price per group) 