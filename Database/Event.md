# Event
An event

Type | Column | Description
---- | ------ | -----------
`serial` | **event_id** | id of example
`varchar` | event_type | (tour/kids summer school/etc)
`integer` | attendee_number |
`int4range` | age_group |
`tsrange` | event_time |
`tsvector` | keywords | maybe change to text array 
[`Location`](Information/Location.md) | location |
[`Program`](Program.md) | farm_program | program category
[`Person`](Person.md) | customer | 
[`Sale`](Sale.md) | ticket | selling data (use quantity to price per group) 