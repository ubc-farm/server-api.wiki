# GET itemlist/:id

Returns items from the Equipment table joined with values from the Items table.

Only some columns from each table are returned:
+ **id** of the equipment
+ **description**
+ **quantity** of this instance of the item
+ **location** corresponds to ID of the location where the item is stored
+ **item**, which corresponds to the ID of the item
+ **name** of the item
+ **supplierId** corresponds to the ID of the person who supplies this item
+ **sku**
+ **value**
+ **salvageValue**

## Resource URL
`https://__host__/api/itemlist`

## Parameters

### shallow
*optional*  
If true, any non-primitive values in the data are replaced with `true`.  
**Example Values:** `true`

### print
*optional*  
Changes the format of the response. 
If equal to `silent`, a blank 204 response is sent instead of the data. 
If equal to `pretty`, the JSON response is prettified and indented with 2 spaces.  
**Example Values:** `pretty`

## Example Request
```http
GET https://__host__/api/itemlist
```

## Example Result
```json
{
  "1": {
    "id": 1,
    "description": "Example apple object",
    "quantity": 10,
    "location": 3,
    "item": 1,
    "name": "Apple",
    "sku": "12",
    "supplierId": 1,
    "value": "2.99",
    "salvageValue": "1.99"
  }
}
```



