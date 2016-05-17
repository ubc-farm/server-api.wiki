# Crop
Data for a crop in a field

Type | Column | Description
---- | ------ | -----------
`bigserial` | **id** |
[`Plant`](Plant) | plant | what kind of crop is this?
[`Field`](Field) | field | field that contains this crop
`integer` | amount | amount of this crop in the field