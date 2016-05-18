# Equipment
Represents an equipment or intentory item

Type | Column | Description
---- | ------ | -----------
`serial` | **equipment_id** | invisible ID key
[`Inventory`](Inventory) | product_data | key for inventory item
`integer` | quantity |
[`Location`](Location) | equipment_location |
`text` | equipment_notes |
`date` | \[purchase_date] | 