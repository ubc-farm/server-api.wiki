# Equipment Usage
Using an equipment or inventory item

Type | Column | Description
---- | ------ | -----------
[`Equipment`](Equipment.md) | equipment_id | key for equipment
`serial` | **usage_id** | invisible ID key
[`Event`](Event.md) | \[event_id] | key for event, if applicale.
`integer` | quantity_used |
`tsrange` | \[usage_time] | not needed if tied to event, or is consumable
[`Sale`](Sale.md) | \[sale_id] | sale id, if equipment is being sold
`text` | usage_note | notes about what the usage is for (maintenance)

* Sections that document equipment use should denote duration used
* needs to calculate avaliability