Moodle 2.6+ instructions
------------------------

1. Install [Moodle **2.6 or higher**](https://download.moodle.org/)


2. Create the [Parent role](http://docs.moodle.org/en/Parent_role#Creating_a_new_role) and note down the Parent role ID (the ending part of the URL is _&roleid=9_ where the ID here is 9, when you are on the page _Viewing the definition of role 'Parent'_)


3. Follow the "Allow an external system to control Moodle" steps (Site administration > Plugins > Web services > Overview)

	3.1 Enable web services: check the box and save (go back to Overview and check the status is _Yes_)

	3.2 Enable protocols: click Enable on the line _XML-RPC protocol_ and save (go back to Overview and check the status is _xmlrpc_)

	3.3 Create a specific user: 

	— Enter a Username

	— Choose an authentication method: _Web services authentication_

	— Enter a Password if required / possible

	— Enter a First name, Surname & Email address

	— Click _Create user_

	3.4 Create a Web Service role (Site administration > Users > Permissions > Define roles)

	— Click _Add a new role_

	— Use role or archetype: _No role_, click Continue

	— Enter the role name

	— Context types where this role may be assigned: check _System_

	— Select _Manager_, _Teacher_, _Student_ & _Parent_ for Allow role assignments

	— Check _Allow_ for the following capabilities (you can find them using ``CTRL + F``): see [list at the bottom of page](#capabilities)

	— Click _Create this role_

	3.5 Assign Web Service role (Site administration > Users > Permissions > Assign system roles)

	— Click the Web Service role

	— Select the Web Service user in Potential users

	— Click _Add_

	3.6 Select a service (Site administration > Plugins > Web services > Overview)

	— Click _Add_ in External services

	— Name the External service

	— Check _Enabled_ and _Authorised users only_

	— Click _Add service_ (go back to Overview)

	3.7 Add functions

	— Click _Functions_ link of the external service and then Add funtions

	— Select all the functions except the deprecated ones

	— Click _Add functions_ (go back to Overview)

	3.8 Select a specific user

	— Click _Authorised users_ link of the external service

	— Select the Web Service user in _Not authorised users_

	— Click _Add_ (go back to Overview)

	3.9 Create a token (Site administration > Plugins > Web services > Manage tokens)

	— Select the Web service user and the Web service created earlier

	— Click _Save changes_

	— Copy the token (ie.: ``639a6beb1992512e44bc69daffd078e3``)

		

4. Configure RosarioSIS

	4.1 Go to School Setup > School Configuration
	
 	— Click _Plugins_
 
 	— Click _Activate_ on the Moodle plugin line

	— Click _Configure_ on the Moodle plugin line

	4.2 Enter the Moodle URL (internet address you use to access Moodle)

	4.3 Enter the Moodle Token (cf. step 3.9)

	4.4 Select the RosarioSIS Student email field (you can create a new Student Field (_Text_ type) by going to Students > Student Fields > General Info)

	4.5 Enter the Moodle Parent role ID (cf. step 2)

	4.6 Click _Save_


Notes
-----
WARNING & LIMITATIONS:
- The plugin is designed and intended for ONE school only in RosarioSIS.
- If you encounter an error related to the Moodle integrator, please activate the debug mode (Site administration > Development > Debugging).

## Capabilities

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
