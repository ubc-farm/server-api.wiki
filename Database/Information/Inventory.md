# Inventory
Represents a type of item in the inventory

Type | Column | Description
---- | ------ | -----------
`serial` | **inventory_id** | invisible ID key
`text` | inventory_name | i.e.: (tractor/till/irrigation sprinkler)
[`Person`](../People/Person.md) | supplier | 
`integer` | product_code |
`text` | inventory_notes |
`boolean` | item_consumable | 
`money` | inventory_value |
`money` | depreciation_rate | 