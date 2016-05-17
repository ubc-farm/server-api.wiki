# Person
Used to represent a person, such as a client or a staff memeber. Can be linked to a user account

Type | Column | Description
---- | ------ | -----------
`String` | name | name of the person
`String` | role | role, such as Client, Staff, CSA_Suscriber
[`User`](User.md) | \[user_account] | user account linked to this person

* denote labour hours