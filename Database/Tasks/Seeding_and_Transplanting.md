# Seeding/Transplanting
Common attribtes for tasks. Task types inherit these attributes and link to the id.

Type | Column | Description
---- | ------ | -----------
[`Task`](Task.md) | **task_id** | same key as parent task
[`Crop`](../Crop.md) | crop | type of crop and variety affected by task
`varchar` | method | method used (direct/nusery/hand)
`point` | hole_spacing | (row, col) spacing between holes, in cm
`numeric` | hole_depth | depth of hole, in cm

* seeds/transplates hole
* seeds/gram