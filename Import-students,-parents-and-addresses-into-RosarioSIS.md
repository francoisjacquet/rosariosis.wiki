There is no tool to automatically import data from an external source into RosarioSIS database.

If you plan to import a students database into RosarioSIS database, here are the tables you should insert into:
_students_, _student_enrollment_

If you will use the Food Service module, do not forget the following two tables:
_food_service_student_accounts_, _food_service_accounts_

If you want to import parents and addresses associated to the students, here are the tables you should insert into:
_address_, _students_join_address_, _students_join_people_, _people_join_contacts_, _people_

Finally, do not forget to update the following sequences with the new IDs:
_STUDENTS_SEQ_, _ADDRESS_SEQ_, _PEOPLE_SEQ_, _STUDENTS_JOIN_PEOPLE_SEQ_, _PEOPLE_JOIN_CONTACTS_SEQ_, _STUDENT_ENROLLMENT_SEQ_, _STUDENTS_JOIN_ADDRESS_SEQ_

If all the above looks mysterious to you, feel free to ask for our [import services](https://www.rosariosis.org/services/).