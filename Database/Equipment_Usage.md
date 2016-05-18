# Equipment Usage
Using an equipment or inventory item

Type | Column | Description
---- | ------ | -----------
[`Equipment`](Equipment) | equipment_info | key for equipment
`serial` | **usage_id** | invisible ID key
[`Event`](Event) | \[event_usage] | key for event, if applicale.
`integer` | quantity_used |
`tsrange` | \[usage_time] | not needed if tied to event, or is consumable
[`Sale`](Sale) | \[selling_usage] | sale id, if equipment is being sold
`text` | usage_note | notes about what the usage is for (maintenance)

* Sections that document equipment use should denote duration used
* needs to calculate avaliability