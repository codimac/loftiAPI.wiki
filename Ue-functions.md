**getAllUes()**

Fetch all UEs from all semesters

Method : GET

Input : none

Return format : `[{
        "ue_id": 1,
        "semester": 1,
        "ects": 9,
        "name": "Sciences et informatique"
    },...]`

Database column equivalent : `'ue.ue_id', 'ue.semester', 'ue.ects', 'ue.name'`

Route : `/ues/`

***

**getUesBySemester($semesterId)**

Fetch all UEs from selected semester

Method : GET

Input : $semesterId

Return format : `[{
        "ue_id": 1,
        "semester": 1,
        "ects": 9,
        "name": "Sciences et informatique"
    },...]`

Database column equivalent : `'ue.ue_id', 'ue.semester', 'ue.ects', 'ue.name'`

Route : `/ues/semesters/{semesterId}`