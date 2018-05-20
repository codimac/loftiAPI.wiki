getAbsByStudent

Fetch all absences of a student

Method : GET

Input : $id

Return format : [{ "firstname": "Henri", "lastname": "Albert", "username": "student", "student_id": 1, "td": 1, "year": 2019 },...]

[{"student_id":107,"absence_id":45,"date":"2018-04-14","justified":1}, ...]

Database column equivalent : 'student.student_id', 'absence.absence_id', 'absence.date', 'absence.justified'

Route : /student/{id}