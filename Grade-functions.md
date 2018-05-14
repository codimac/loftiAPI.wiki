[V1] Il manque encore les routes + revoir la gestion de récupération et des coeff avec la nouvelle table devoir (assignment)


## Grades for one student

**getGradesStudent($student_id)** 

Fetch all the grade for one student

Method : GET

Input : $student_id

Return format : `[ {"grade" : value, "coefficient" : value, "name" : "name"},...] `

Route : /grades/student/{student_id};

Sorted by subject.name 


***


**getGradesStudentSubject(Request $request)** 

Fetch all the grade for one student in a given subject

Method : GET

Input : request (student_id, subject_id)

Return $grades with column (grade.grade, grade.coefficient, subject.name)


***


**getGradesStudentUe(Request $request)** 

Fetch all the grade for one student in a given UE

Method : GET

Input : request (student_id, subject_id)

Return $grades with column (subject.name, subject.coefficient, grade.grade, grade.coefficient)
   
Sorted by subject.name


***


**getGradesStudentSemester(Request $request)** 

Method : GET

Fetch all the grade for one student in a given semester

Input : request (student_id, subject_id)

Return $grades with column (ue.name, subject.name, subject.coefficient ,grade.grade, grade.coefficient)
   
Sorted by ue.name




	
## Grades for one promo

**getGradesPromoSubject(Request $request)** 

Method : GET

Fetch all the grade for a promo in a given subject

Input : request (promo, subject_id)

Return $grades with column (grade.grade, grade.coefficient)


***


**getGradesPromoUe(Request $request)** 

Fetch all the grade for a promo in a given UE

Method : GET

Input : request (promo, ue_id)

Return $grades with column (subject.name, subject.coefficient, grade.grade, grade.coefficient)

Sorted by subject.name

***


**getGradesPromoUe(Request $request)** 

Fetch all the grade for a promo in a given semester

Method : GET

Input : request (promo, semester_id)

Return $grades with column (ue.name, subject.name, subject.coefficient, grade.grade, grade.coefficient)

Sorted by ue.name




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
	
