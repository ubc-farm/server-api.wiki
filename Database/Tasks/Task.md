# Task
Common attribtes for tasks. Task types inherit these attributes and link to the id.

Type | Column | Description
---- | ------ | -----------
`serial` | **task_id** | invisible ID key
`tsrange` | task_time | time for task
`interval` | task_worked_time | time taken to complete task

* data should autofill as applicable