# Sale
Common format to represent sales information

Type | Column | Description
---- | ------ | -----------
`varchar` | sale_item | name of item
`integer` | quantity | 
`money` | price | 
`date` | sale_date | future dates represent pre-order required date
[`Person`](Person.md) | customer | customer information
`varchar` | farm_program | program category
[`Plant`](Plant.md) | \[plant_type] | plant being ordered (if needed)

* denote labour hours