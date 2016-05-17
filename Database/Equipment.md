# Equipment
Represents an equipment or intentory item

Type | Column | Description
---- | ------ | -----------
`serial` | **equipment_id** | invisible ID key
[`Inventory`](Information/Inventory.md) | inventory_id | key for inventory item
`integer` | quantity |
[`Location`](Information/Location.md) | equipment_location |
`text` | equipment_notes |
`date` | \[purchase_date] | 