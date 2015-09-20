Moodle 2.6+ instructions
------------------------

**Warning: a bug related to Moodle 2.9 has been [reported here](https://github.com/francoisjacquet/rosariosis/issues/110)**

1. Install [Moodle **2.6 or higher**](http://download.moodle.org/)


2. Create the [Parent role](https://docs.moodle.org/26/en/Parent_role#Creating_a_new_role) and note down the Parent role ID (the ending part of the URL is _&roleid=9_ where the ID here is 9, when you are on the page _Viewing the definition of role 'Parent'_)


3. Follow the "Allow an external system to control Moodle" steps (Administration > Site administration > Plugins > Web services > Overview)

	3.1 Enable web services: check the box and save (go back to Overview and check the status is _Yes_)

	3.2 Enable protocols: click Enable on the line _XML-RPC protocol_ and save (go back to Overview and check the status is _xmlrpc_)

	3.3 Create a specific user: 

	— 3.3.1 Enter a Username

	— 3.3.2 Choose an authentication method: _Web services authentication_

	— 3.3.3 Enter a Password if required / possible

	— 3.3.4 Enter a First name, Surname & Email address

	— 3.3.5 Click _Create user_

	3.4 Create a Web Service role (Administration > Site administration > Users > Permissions > Define roles)

	— 3.4.1 Click _Add a new role_

	— 3.4.2 Use role or archetype: _No role_, click Continue

	— 3.4.3 Enter the role name

	— 3.4.4 Context types where this role may be assigned: check _System_

	— 3.4.5 Select _Manager_, _Teacher_, _Student_ & _Parent_ for Allow role assignments

	— 3.4.6 Check _Allow_ for the following capabilities (you can search for them via ``CTRL + F``): see [list at the bottom of page](#capabilities)

	— 3.4.7 Click _Create this role_

	3.5 Assign Web Service role (Administration > Site administration > Users > Permissions > Assign system roles)

	— 3.5.1 Click the Web Service role

	— 3.5.2 Select the Web Service user in Potential users

	— 3.5.3 Click _Add_

	3.6 Select a service (Administration > Site administration > Plugins > Web services > Overview)

	— 3.6.1 Click _Add_ in External services

	— 3.6.2 Name the External service

	— 3.6.3 Check _Enabled_ and _Authorised users only_

	— 3.6.4 Click _Add service_ (go back to Overview)

	3.7 Add functions

	— 3.7.1 Click _Functions_ link of the external service and then Add funtions

	— 3.7.2 Select all the functions except the deprecated ones

	— 3.7.3 Click _Add functions_ (go back to Overview)

	3.8 Select a specific user

	— 3.8.1 Click _Authorised users_ link of the external service

	— 3.8.2 Select the Web Service user in _Not authorised users_

	— 3.8.3 Click _Add_ (go back to Overview)

	3.9 Create a token (Administration > Site administration > Plugins > Web services > Manage tokens)

	— 3.9.1 Select the Web service user and the Web service created earlier

	— 3.9.2 Click _Save changes_

	— 3.9.3 Copy the token (ie.: ``639a6beb1992512e44bc69daffd078e3``)

		

4. Configure RosarioSIS

	4.1 Login to RosarioSIS and go to Students > Student Fields > General Info

	4.2 Click the *+* icon, enter _email_ as the Field Name, select _Text_ for Data Type and click _Save_

	4.3 Note down the RosarioSIS Student email field ID. When you point on the email field link in the Student Fields list (the ending part of the URL is ``&id=2`` where the ID here is 2).

	4.4 Go to School Setup > School Configuration
	
 	— 4.4.1 **Note: skip to step 5.6 if you have RosarioSIS version 2.6 or lower** Click _Plugins_
 
 	— 4.4.2 Click _Activate_ on the Moodle plugin line

	— 4.4.3 Click _Configure_ on the Moodle plugin line

	4.5 Enter the Moodle URL (internet address you use to access Moodle)

	4.6 Enter the Moodle Token (cf. step 3.9.3)

	4.7 Enter the RosarioSIS Student email field ID (cf. step 4.3)

	4.8 Enter the Moodle Parent role ID (cf. step 2)

	4.9 Click _Save_


Notes
-----
WARNING & LIMITATIONS:
- The plugin is designed and intended for ONE school only in RosarioSIS.
- If you encounter an error related to the Moodle integrator, please activate the debug mode (Administration > Site administration > Development > Debugging).

##Capabilities

<pre>
enrol/manual:enrol
mod/forum:viewdiscussion
mod/forum:viewqandawithoutposting
moodle/calendar:manageentries
moodle/category:viewhiddencategories
moodle/category:manage
moodle/cohort:manage
moodle/cohort:view
moodle/cohort:assign
moodle/course:managegroups
moodle/course:useremail
moodle/course:viewparticipants
moodle/course:update
moodle/course:viewhiddencourses
moodle/course:view
moodle/course:create
moodle/course:visibility
moodle/course:delete
moodle/course:manageactivities
moodle/course:changecategory
moodle/course:changefullname
moodle/course:changeshortname
moodle/course:changeidnumber
moodle/course:changesummary
moodle/notes:manage
moodle/notes:view
moodle/role:assign
moodle/user:create
moodle/user:viewdetails
moodle/user:viewhiddendetails
moodle/user:update
moodle/user:delete
moodle/site:accessallgroups    
moodle/site:sendmessage
moodle/backup:backupcourse
moodle/backup:backuptargetimport
moodle/restore:restorecourse
moodle/restore:restoretargetimport
moodle/grade:edit
moodle/grade:manage
moodle/grade:manageletters
mod/assign:grade
moodle/course:enrolreview (if available)
moodle/site:viewparticipants (if available)
moodle/role:review (if available)
moodle/grade:view (if available)
moodle/grade:viewall (if available)
moodle/grade:viewhidden (if available)
moodle/comment:view (if available)
moodle/rating:view (if available)
report/completion:view (if available)
mod/data:viewentry (if available)
enrol/manual:unenrol (if available)
gradereport/user:view (if available)
webservice/xmlrpc:use
</pre>
