[V1] Il manque encore les routes + revoir la gestion de récupération et des coeff avec la nouvelle table devoir (assignment)


## Grades for one student

**getGradesStudent(Request $request)** 

Fetch all the grade for one student

Input : request (student_id)

Return $grades with column (grade.grade, grade.coefficient, subject.name)

Sorted by subject.name 


***


**getGradesStudentSubject(Request $request)** 

Fetch all the grade for one student in a given subject

Input : request (student_id, subject_id)

Return $grades with column (grade.grade, grade.coefficient, subject.name)


***


**getGradesStudentUe(Request $request)** 

Fetch all the grade for one student in a given UE

Input : request (student_id, subject_id)

Return $grades with column (subject.name, subject.coefficient, grade.grade, grade.coefficient)
   
Sorted by subject.name


***


**getGradesStudentSemester(Request $request)** 

Fetch all the grade for one student in a given semester

Input : request (student_id, subject_id)

Return $grades with column (ue.name, subject.name, subject.coefficient ,grade.grade, grade.coefficient)
   
Sorted by ue.name




	
## Grades for one promo

**getGradesPromoSubject(Request $request)** 

Fetch all the grade for a promo in a given subject

Input : request (promo, subject_id)

Return $grades with column (grade.grade, grade.coefficient)


***


**getGradesPromoUe(Request $request)** 

Fetch all the grade for a promo in a given UE

Input : request (promo, ue_id)

Return $grades with column (subject.name, subject.coefficient, grade.grade, grade.coefficient)

Sorted by subject.name

***


**getGradesPromoUe(Request $request)** 

Fetch all the grade for a promo in a given semester

Input : request (promo, semester_id)

Return $grades with column (ue.name, subject.name, subject.coefficient, grade.grade, grade.coefficient)

Sorted by ue.name




## Add Delete Update grades 

**addGradesAssignment(Request $request)**

Add grades and assignments associated
Input : ?


***

**updateGrade(Request $request)**

Update a grade to a student

Input : request (grade, coefficient)


***

**deleteGrade(Request $request)**

Delete a grade from a student

Input : request (grade_id)
	
