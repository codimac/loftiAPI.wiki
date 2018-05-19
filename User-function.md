**getAuthUser()**

Fetch informations about the connected user

Method : GET

Input : none

Return format : `{
    "user_id": 1,
    "lastname": "Donard",
    "firstname": "Sylvie",
    "username": "root",
    "role_id": 1
}`

Database column equivalent : `'user.firstname', 'user.lastname', 'user.username', 'user.role_id'`

Route : `/users/me`

***

**isAdmin()**

Fetch role_id from the connected user (1 for administrator, 0 for student)

Method : GET

Input : none

Return format : `1`

Database column equivalent : `'user.role_id'`

Route : `/users/role`

***
