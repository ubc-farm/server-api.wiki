# Crop
Data for a crop in a field

Type | Column | Description
---- | ------ | -----------
`bigserial` | **crop_id** |
[`Plant`](Plant) | crop_type | what kind of crop is this?
[`Field`](Field) | crop_field | field that contains this crop
`integer` | crop_quantity | amount of this crop in the field
`text` | predicted_nutrient_req | predicted nutrients required

* estimated yield
* last scouting
* current status
* pre-orders
* tasks
* timeline
* nutrients

