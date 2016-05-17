# Sale
Common format to represent sales information

Type | Column | Description
---- | ------ | -----------
`serial` | **sale_id** | invisible ID key
`integer` | quantity | amount being sold
`money` | price | price for the entire quanity
`date` | sale_date | future dates represent pre-order required date
[`Person`](Person) | customer | customer information
[`Program`](Program) | farm_program | program category