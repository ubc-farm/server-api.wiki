# Seeding/Transplanting
Seeding and transplating tasks

Type | Column | Description
---- | ------ | -----------
[`Task`](Task.md) | **task_id** | same key as parent task
[`Crop`](../Crop.md) | crop | type of crop and variety affected by task
`varchar` | seed_method | method used (direct/nusery/hand)
`point` | seed_hole_spacing | (row, col) spacing between holes, in cm
`numeric` | seed_hole_depth | depth of hole, in cm

* seeds/transplates hole
* seeds/gram