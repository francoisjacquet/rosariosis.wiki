# Tips & Did you knows for Administrators, Teachers, Students & Parents

Translations in french & spanish: [Astuces & Le saviez-vous](https://www.rosariosis.org/fr/tips-did-you-knows/) & [Trucos & Sabía usted que](https://www.rosariosis.org/es/tips-did-you-knows/)

RosarioSIS as **Android & iOs app**: use Chrome or Safari's "Add to homescreen" menu. 

Parent:
-------
Parents can consult their child's absences and grades in **real-time**.

Parents get alerted when their child's food service balance is getting low.


Student:
--------
Students can consult their upcoming assignments in the Calendar.

Setup polls for your students to rate their teachers at the end of school year (_School Setup > Portal Polls_).

Students can easily print their **time table** (_Scheduling > Print Schedules_).

Your school restaurant / cafeteria chef can post the menus (_Food Service > Daily Menus_).

Teacher:
--------
Teachers can only access the students in their class.

Teachers can print **facebooks** at the beginning of the school year to visually remember students (_Scheduling > Print Class Pictures_).

When taking Attendance or entering Grades, teachers can pass the mouse over the student's name to see his photo.

Teachers can only take attendance within a certain number of days before and after the school day (_School Setup > School Configuration > Attendance_).

Teachers can set **default points** to their Assignments, for easy grade taking.

Teachers can enter an asterisk (*) in the gradebook to excuse a student (_Grades > Grades_).

Teachers can easily **share their comments** on a student (_Students > Student Info > Comments tab_).

Teachers can set their own grading scale if allowed (_Grades > Configuration_).

Administrator:
--------------
Consult the [**Helpful Tips PDF for RosarioSIS**](https://www.rosariosis.org/wp-content/uploads/2015/01/RosarioSIS_Helpful_Tips.pdf).

Share your school events via the Calendar.

Administrators can easily limit the visibility of Portal Notes to students or teachers only.

Embed **Youtube videos** or attach **Word** / **Excel** documents to Portal Notes, for better communication with students.

Get the **upcoming birthdays** list in one click (_Students > Advanced Report_).

Be notified of new **discipline referrals** when you login.

Follow the **medical folder**, the immunizations of each student (_Students > Student Info > Medical tab_).

Easily create new fields and tabs to track *psychological* information for example (_Students > Student Fields_).

New **profiles** can be created, for example for the school nurse to only access the Medical profiles of the students (_Users > Profiles_).

To create **Parent** accounts, you have 3 options:
- Create accounts manually (_Users &gt; Add a User_, select "Parent" as Profile).
- Activate the "Create User Account" functionality (in _School Setup &gt; School Configuration_). Parents can then create their own account. You will have to manually activate their account (first created with the "No Access" profile).
- Create Parent users using the student contacts (see _Students &gt; Student Info &gt; Addresses & Contacts_ tab). You can do this using the _Students &gt; Create Parent Users_ program.


Manage more than one school (a school district), with shared teachers, all within the same instance of RosarioSIS (_School Setup > Add a School / Copy School_).

You can create **multiple calendars**, each one with its own school days. You can then associate the right calendar to distinct course periods or categories of students.

RosarioSIS can handle a school calendar made of numbered days. For example, with a school week of 3 days (day 1, day 2, day 3).

RosarioSIS is flexible: you can setup Marking Periods to have 4 semesters and 12 quarters.

You have a course period that runs only on certain days, without a weekly pattern? **Block periods** instead of classical school Periods can be setup (_School Setup > Periods_). Then, just select which days has the block in the Calendar. Finally, a course period can be associated to that block.

Keep track of **credit hours** of each course and display them in the Transcripts (_Scheduling > Courses_).

Write personalized **letters** to students in bulk within RosarioSIS, ready to print!

Print year wide **attendance summaries** to easily spot problems of absenteeism (_Attendance > Attendance Summary_).

Add your own fields to the Find a Student screen (_Users > My Preferences > Student Fields_).

Easily **group** students to later schedule them by group:
- add a "Group" field via the _Students > Student Fields_ program.
- Assign the groups in bulk via the _Students > Group Assign Student Info_ program.
- Add the "Group" field to the Find a Student screen via the _Users > My Preferences > Student Fields_ program

Let Students add their own Class Requests: check the "Can Edit" box for the _Scheduling > Requests_ program in _Users > Profiles_.

Self registered students are not automatically enrolled, yet they cannot login. You can **enrolled them in group** using the _Students > Group Assign Student Info_ program. After having _Included Inactive Students_ in your search, fill in the _Attendance Start Date this School Year_ field.

Administrators can easily share links within the **Resources** module.

Any module you do not use can be deactivated (_School Setup > School Configuration > Modules_).

If the students already have an **ID** or **number**, RosarioSIS can let you enter it when adding a new student (_Students > Add a Student_).

**Password lost**? You can change the password of any user or student at any time.

Requisites to generate **Report Cards**:

- Each course period must be associated to a grading scale (see _Scheduling > Courses > Course Periods options_).
- Teachers must post final grades (see _Grades > Input Final Grades_). To calculate the final grade as the assignment grades average, click the "Get Gradebook Grades" link.
- Teachers are allowed to post final grades within specific dates (see _School Setup > Marking Periods_).

**Students Rollover** is based on:

- Rolling / Retention Options (see _Students > Student Info > General Info_ tab)
- Next Grade (see _School Setup > Grade Levels > Next Grade_ column)

Server Administrator
--------------------

You can upload all the students *photos* at once, directly in the _assets/StudentPhotos/[school_year]/_ folder. Just name the photos this way: _1.jpg_ where 1 is the student ID.

Cliparts and frames can be uploaded to the _assets/ClipArts/_ & _assets/Frames/_ folders to **illustrate Honor Roll** certificates.

Food Service icons can be uploaded to the _assets/FS_icons/_ folder to **illustrate Menu items**.

Rebrand RosarioSIS: replace RosarioSIS logo with **your logo**. Go to the _assets/themes/WPadmin/_ folder and replace the _logo.png_ image file with your logo.

Cannot install **wkhtmltopdf**? Pages will be output in HTML. Still, you can generate a **PDF** using your browser's Print functionality. In Firefox, go to _File > Print > Print to File_ and select _PDF_ as _Output format_.
