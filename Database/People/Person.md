# Person
Used to represent a person, such as a client or a staff memeber. Can be linked to a user account. Could also represent a company

Type | Column | Description
---- | ------ | -----------
`serial` | **person_id** | invisible ID key
`text` | person_name | name of the person
`varchar` | person_role | role, such as Client, Staff, Supplier
[`User`](User) | \[user_account] | user account linked to this person
`text` | \[person_email] | email address
`varchar` | \[person_phone] | phone number
`text` | \[person_mail_address] | mailing address
`text` | \[person_physical_address] | physical address