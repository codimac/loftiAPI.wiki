**getAllStudents()**

Fetch all students from all promotions

Method : GET

Input : none

Return format : `[{
        "firstname": "Henri",
        "lastname": "Albert",
        "username": "student",
        "student_id": 1,
        "td": 1,
        "year": 2019
    },...]`

Database column equivalent : `'user.firstname', 'user.lastname', 'user.username', 'student.student_id', 'student.td', 'promo.year'`

Route : `/promos/`

***

**getStudentsByPromo($year)**

Fetch all students from selected promotion

Method : GET

Input : $year

Return format : `[{
        "firstname": "Henri",
        "lastname": "Albert",
        "username": "student",
        "student_id": 1,
        "td": 1,
        "year": 2019
    },...]`

Database column equivalent : `'user.firstname', 'user.lastname', 'user.username', 'student.student_id', 'student.td', 'promo.year'`

Route : `/promos/{year}`

***

**getSemestersByPromo($year)**

Calculate the two semesters which constitute the year using current date

Method : GET

Input : $year

Return format : `{
    "semesters": [
        3,
        4
    ],
    "name": "IMAC 2"
}`

Route : `/promos/{year}/semesters`

***