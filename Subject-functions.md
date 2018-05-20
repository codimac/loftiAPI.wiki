**getSubjectsByUe($ueId)**

Fetch all subjects from selected UE

Method : GET

Input : $ueId

Return format : `[{
        "subject_id": 1,
        "name": "Programmation et algorithmique",
        "coefficient": 1,
        "ue_id": 1
    },...]`

Database column equivalent : `'subject.subject_id', 'subject.name', 'subject.coefficient', 'subject.ue_id'`

Route : `/subjects/ues/{ueId}`

***

**getSubjectsBySemester($semesterId)**

Fetch all subjects from selected semester

Method : GET

Input : $semestrerId

Return format : `[{
        "subject_id": 13,
        "name": "Programmation et algorithmique",
        "coefficient": 3,
        "ue_id": 5
    },...]`

Database column equivalent : `'subject.subject_id', 'subject.name', 'subject.coefficient', 'subject.ue_id'`

Route : `/semesters/{semestrerId}`

***

**getSubjectsByPromo($year)**

Fetch all subjects from selected promotion

Method : GET

Input : $year

Return format : `[{
        "subject_id": 13,
        "name": "Programmation et algorithmique",
        "coefficient": 3,
        "ue_id": 5
    },...]`

Database column equivalent : `'subject.subject_id', 'subject.name', 'subject.coefficient', 'subject.ue_id'`

Route : `/promos/{year}`