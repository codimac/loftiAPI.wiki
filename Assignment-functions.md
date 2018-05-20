**addAssignment()** 

Add one assignment and if included, grades obtained by students

Method : POST

Input : request (name, description, coefficient, grades[[student_id => "value", "subject_id" => value],..]) 

Return code : 200 (success), 403 (forbidden)

Route : `/assignments/add`