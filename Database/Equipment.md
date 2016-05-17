# Equipment
Represents an equipment or intentory item

Type | Column | Description
---- | ------ | -----------
`serial` | **equipment_id** | invisible ID key
`varchar` | equipment_name | i.e.: (tractor/till/irrigation sprinkler)
`integer` | quantity |
[`Person`](Person.md) | supplier | 
`integer` | product_code |
`date` | maintenance_start |
`date` | maintenance_end |
`varchar` | location |
`text` | notes |
`boolean` | for_sale |
`boolean` | consumable | 

* Sections that document equipment use should denote duration used
* needs to calculate avaliability