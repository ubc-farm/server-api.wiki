# Assignment
Helper table to connect people with their assignment events, etc.

Type | Column | Description
---- | ------ | -----------
`serial` | **assignment_id** | invisible ID key
[`Person`](Employee) | assigned_employee | key to person
[`Event`](Event) | \[assigned_event] | event person is assigned to, required for events
[`Task`](Task) | \[assigned_task] | task person is assigned to, required for tasks
`tsrange` | \[assignment_time] | if different from the event 
[`Location`](Location) | \[assignment_location] | if different from the event