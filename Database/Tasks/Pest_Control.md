# Pest Control Task
Task for pest control

Type | Column | Description
---- | ------ | -----------
[`Task`](Task) | **task_id** | same key as parent task
[`Chemical`](Chemical) | chemical | Key of chemical used
`numeric` | application_rate | 
[`Location`](Location) | location |
`interval` | interval_entry |
`interval` | interval_harvest |
`point` | water_mix_ratio | ratio water:mix -> (water, mix) 

* Possibly make this and fertilizer inherit from a common table