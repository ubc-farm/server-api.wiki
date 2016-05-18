# Sale
Common format to represent sales information

Type | Column | Description
---- | ------ | -----------
`serial` | **sale_id** | invisible ID key
`integer` | sale_quantity | amount being sold
`money` | selling_price | price for the entire quanity
`date` | sale_date | future dates represent pre-order required date
[`Person`](Person) | customer | customer information