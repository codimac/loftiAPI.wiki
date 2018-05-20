getAbsByStudent

Fetch all absences of a student

Method : GET

Input : $id

Return format : [{"student_id":107,"username":"bbradtke","absence_id":45,"date":"2018-04-14","justified":1}, ...]

Database column equivalent : 'student.student_id', 'user.username', 'absence.absence_id', 'absence.date', 'absence.justified'

Route : /student/{id}