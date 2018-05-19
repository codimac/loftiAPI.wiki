**getStudent($studentId)** 

Fetch informations about any student

Method : GET

Input : $studentId

Return format : `[{
        "firstname": "Henri",
        "lastname": "Albert",
        "username": "student",
        "student_id": 1,
        "td": 1,
        "year": 2019
    }]`

Database column equivalent : `'user.firstname', 'user.lastname', 'user.username', 'student.student_id', 'student.td', 'promo.year'`
  
Route : `/students/{studentId}`