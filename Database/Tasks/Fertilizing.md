# Fertilizing Task
Task for fertilizing

Type | Column | Description
---- | ------ | -----------
[`Task`](Task.md) | **task_id** | same key as parent task
[`Chemical`](../Chemical.md) | fertilizer | Key of chemical used
`numeric` | fertilizer_quantity | quantity of fertilizer in kg
`point` | water_mix_ratio | ratio water:mix -> (water, mix) 

* The application can produce alerts based on soil chemistry data