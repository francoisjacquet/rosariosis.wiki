To import a students database from a **CSV or Excel file**, you can use the [**Students Import module**](https://www.rosariosis.org/students-import-module/).

If you instead plan to **manually** import a students database into RosarioSIS, here are the tables you should insert into:
_students_, _student_enrollment_

If you will use the Food Service module, do not forget the following two tables:
_food_service_student_accounts_, _food_service_accounts_

If you want to import parents and addresses associated to the students, here are the tables you should insert into:
_address_, _students_join_address_, _students_join_people_, _people_join_contacts_, _people_

Finally, do not forget to update the following sequences with the new IDs:
_STUDENTS_SEQ_, _ADDRESS_SEQ_, _PEOPLE_SEQ_, _STUDENTS_JOIN_PEOPLE_SEQ_, _PEOPLE_JOIN_CONTACTS_SEQ_, _STUDENT_ENROLLMENT_SEQ_, _STUDENTS_JOIN_ADDRESS_SEQ_

If the Students Import module does not fit (other file format, formatting...), and the above looks mysterious to you, feel free to ask for our [custom import service](https://www.rosariosis.org/services/).