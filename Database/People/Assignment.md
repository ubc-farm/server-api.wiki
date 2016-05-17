# Assignment
Helper table to connect people with their assignment events, etc.

Type | Column | Description
---- | ------ | -----------
`serial` | **assignment_id** | invisible ID key
[`Person`](Employee.md) | assigned_employee | key to person
[`Event`](../Event.md) | \[assigned_event] | event person is assigned to, required for events
[`Task`](../Tasks/Task.md) | \[assigned_task] | task person is assigned to, required for tasks
`tsrange` | \[assignment_time] | if different from the event 
[`Location`](../Information/Location.md) | \[assignment_location] | if different from the event