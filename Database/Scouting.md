# Scouting
Historial scouting details

Type | Column | Description
---- | ------ | -----------
`serial` | **event_id** | id of example
`text` | event_name | name of event
`varchar` | event_type | (tour/kids summer school/etc)
`integer` | attendee_number |
`int4range` | age_group |
`tsrange` | event_time | time where the event occurs
`tsvector` | keywords | maybe change to text array 
[`Location`](Location) | location |
[`Program`](Program) | farm_program | program category
[`Sale`](Sale) | ticket | selling data (use quantity to price per group) 