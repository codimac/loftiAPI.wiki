[V2] Fonction méthode get ok (pas de gestion d'erreur pour l'instant), il reste les fonctions relatives à l'ajout, mise à jour, suppression


## Grades for one student

**getGradesStudent($student_id)** 

Fetch all the grade for one student

Method : GET

Input : $student_id

Return format : `[ {"grade" : value, "coefficient" : value, "name" : "name"},...] `

Database column equivalent : grade.grade, grade.coefficient, subject.name)

Route : /grades/student/{student_id}


***


**getGradesStudentSubject(Request $request)** 

Fetch all the grade for one student in a given subject

Method : GET

Input : $student_id, $subject_id

Return format : `[ {"grade" : value, "coefficient" : value},...]`

Database column equivalent : grade.grade, grade.coefficient)

Route : /grades/student/{student_id}/subject/{subject_id}

***


**getGradesStudentUe(Request $request)** 

Fetch all the grade for one student in a given UE

Method : GET

Input : $student_id, $ue_id

Return format : `[ {"name" : "name", "coefficient" : value, "grade" : value, "coefficient" : value},...]`

Database column equivalent : subject.name, subject.coefficient, grade.grade, grade.coefficient)
   
Route : /grades/student/{student_id}/ue/{ue_id}


***


**getGradesStudentSemester(Request $request)** 

Fetch all the grade for one student in a given semester

Method : GET

Input : $student_id, $subject_id

Return format : `[ {"name" : "name", "name" : "name", "coefficient" : value, "grade" : value, "coefficient" : value},...]`

Database column equivalent : ue.name, subject.name, subject.coefficient, grade.grade, grade.coefficient)

Route : /grades/student/{student_id}/semester/{semester_id}


	
## Grades for one promo

**getGradesPromoSubject(Request $request)** 

Method : GET

Fetch all the grade for a promo in a given subject

Input : $promo, $subject_id

Return format : `[ {"grade" : value, "coefficient" : value},...]`

Database column equivalent : grade.grade, grade.coefficient

Route : /grades/promo/{promo_id}


***


**getGradesPromoUe(Request $request)** 

Fetch all the grade for a promo in a given UE

Method : GET

Input : request (promo, ue_id)

Return format : `[ {"name" : "name", "coefficient" : value, "grade" : value, "coefficient" : value},...]`

Database column equivalent : subject.name, subject.coefficient, grade.grade, grade.coefficient

Route : /grades/promo/{promo_id}/ue/{ue_id}

***


**getGradesPromoUe(Request $request)** 

Fetch all the grade for a promo in a given semester

Method : GET

Input : request (promo, semester_id)

Return format : `[ {"name" : "name", "name" : "name", "coefficient" : value, "grade" : value, "coefficient" : value},...]`

Database column equivalent : ue.name, subject.name, subject.coefficient, grade.grade, grade.coefficient

Route : /grades/promo/{promo_id}/semester/{semester_id}




## Add Delete Update grades 

**addGradesAssignment(Request $request)**

Add grades and assignments associated

Method : POST

Input : ?


***

**updateGrade(Request $request)**

Update a grade to a student

Method : PUT

Input : request (grade, coefficient)


***

**deleteGrade(Request $request)**

Delete a grade from a student

Method : DELETE

Input : request (grade_id)
	
