**getAbsByStudent($student_id)**

Fetch all absences of a student

Method : GET

Input : $id

Return format : `[{"student_id": 107,"username": "bbradtke","absence_id": 45,"date": "2018-04-14","justified": 1},...]`

Database column equivalent : `'student.student_id', 'user.username', 'absence.absence_id', 'absence.date', 'absence.justified'`

Route : `/student/{id}`


***


**getTopAbsStudentsByPromo($year)**

Fetch the ten students witch have most absences in a promo 

Method : GET

Input : $year

Return format : `[{"user_id":108,"username":"bbradtke","lastname":"Bradtke","firstname":"Bulah","promo_id":3,"td":2,"abs_count":3,"student_id":107},...]`

Database column equivalent : `'user.user_id', 'user.username', 'user.lastname', 'user.firstname','student.promo_id', 'student.td', DB::raw('count(*) as abs_count, student.student_id'`

Route : `/absences/{promo}`