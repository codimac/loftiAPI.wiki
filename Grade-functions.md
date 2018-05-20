## Grades for one student

**getGradesStudent()** 

Fetch all the grade for one student

Method : GET

Input : $student_id

Return format : `[ {"subject_name" : "name", "grade" : value, "grade_coefficient" : value},...] `

Database column equivalent : subject.name, grade.grade, assignment.coefficient)

Errors code : 415 (invalid input), 400 (no results corresponding to the request)

Route : /grades/students/{student_id}


***


**getGradesStudentSubject()** 

Fetch all the grade for one student in a given subject

Method : GET

Input : $student_id, $subject_id

Return format : `[ {"grade" : value, "grade_coefficient" : value},...]`

Database column equivalent : grade.grade, assignment.coefficient)

Errors code : 415 (invalid input), 400 (no results corresponding to the request)

Route : /grades/student/{student_id}/subjects/{subject_id}

***


**getGradesStudentUe()** 

Fetch all the grade for one student in a given UE

Method : GET

Input : $student_id, $ue_id

Return format : `[ {"subject_name" : "name", "subject_coefficient" : value, "grade" : value, "grade_coefficient" : value},...]`

Database column equivalent : subject.name, subject.coefficient, grade.grade, assignment.coefficient)

Errors code : 415 (invalid input), 400 (no results corresponding to the request)
   
Route : /grades/students/{student_id}/ues/{ue_id}


***


**getGradesStudentSemester()** 

Fetch all the grade for one student in a given semester

Method : GET

Input : $student_id, $semester

Return format : `[ {"ue_name" : "name", "subject_name" : "name", "subject_coefficient" : value, "grade" : value, "grade_coefficient" : value},...]`

Database column equivalent : ue.name, subject.name, subject.coefficient, grade.grade, assignment.coefficient)

Errors code : 415 (invalid input), 400 (no results corresponding to the request)

Route : /grades/students/{student_id}/semesters/{semester_id}


	
## Grades for one promo

**getGradesPromoSubject()** 

Method : GET

Fetch all the grade for a promo in a given subject

Input : $year, $subject_id

Return format : `[ {"student.student_id : value", "grade" : value, "grade_coefficient" : value},...]`

Database column equivalent : student.student_id, grade.grade, assignment.coefficient

Errors code : 415 (invalid input), 400 (no results corresponding to the request)

Route : /grades/promos/{promo_id}


***


**getGradesPromoUe()** 

Fetch all the grade for a promo in a given UE

Method : GET

Input : $year, $ue_id

Return format : `[ {"student.student_id : value", "subject_name" : "name", "subject_coefficient" : value, "grade" : value, "grade_coefficient" : value},...]`

Database column equivalent : student.student_id, subject.name, subject.coefficient, grade.grade, assignment.coefficient

Errors code : 415 (invalid input), 400 (no results corresponding to the request)

Route : /grades/promos/{promo_id}/ues/{ue_id}

***


**getGradesPromoUe()** 

Fetch all the grade for a promo in a given semester

Method : GET

Input : $year, $semester

Return format : `[ {"student.student_id : value", "ue_name" : "name", "subject_name" : "name", "subject_coefficient" : value, "grade" : value, "grade_coefficient" : value},...]`

Database column equivalent : student.student_id, ue.name, subject.name, subject.coefficient, grade.grade, assignment.coefficient

Errors code : 415 (invalid input), 400 (no results corresponding to the request)

Route : /grades/promos/{promo_id}/semesters/{semester_id}

## ADD 

**addGrade()** 

add one grade to a student in a given subject and assignment

Method : POST

Input : $student_id, $grade, $subject_id

Return code : 200 (success), 403 (forbidden)

Route : /grades/add
