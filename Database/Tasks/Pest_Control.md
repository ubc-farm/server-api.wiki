# Pest Control Task
Task for pest control

Type | Column | Description
---- | ------ | -----------
[`Task`](Task.md) | **task_id** | same key as parent task
[`Chemical`](../Chemical.md) | chemical | Key of chemical used
`numeric` | application_rate | 
[`Location`](../Information/Location.md) | location |
`interval` | interval_entry |
`interval` | interval_harvest |
`point` | water_mix_ratio | ratio water:mix -> (water, mix) 

* Possibly make this and fertilizer inherit from a common table