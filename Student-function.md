**getStudent($studentId)** 

Fetch informations about any student

Method : POST

Input : $studentId

Return format : `[{
        "firstname": "Henri",
        "lastname": "Albert",
        "username": "student",
        "student_id": 1,
        "td": 1,
        "year": 2019
    }]`
  
Route : `/students/{studentId}`