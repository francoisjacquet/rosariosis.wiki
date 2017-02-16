Note: Below we are going to edit PHP files. You may want to install [Notepad++](https://notepad-plus-plus.org/) first to get syntax highlighting for these files.

## Check for PostgreSQL

Your (shared) hosting provider should provide you with PostgreSQL databases. Check for PostgreSQL support before going any further.

![PostgreSQL cPanel Databases](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/1_cPanel_PostgreSQL_databases_menu.png)


## Download RosarioSIS

[Download RosarioSIS](https://www.rosariosis.org/download/) and extract the project files on your computer.

## Create database

1. Go to **cPanel**

2. Enter the **PostgreSQL Database Wizard**.

   ![PostgreSQL Database Wizard](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/1_cPanel_PostgreSQL_databases_menu.png)

3. Create the database, for example: "sisdb". Note the _complete_ name down (for example `rosario_sisdb`). Click "Create Database".

4. Create a database user, for example: "sisuser", and set a password. Note the _complete_ username (for example `rosario_sisuser`) and password down. Click "Create User".

5. Add a User to the Database. Click "Submit".

6. Return to cPanel Home and enter **phpPgAdmin**.

   ![phpPgAdmin](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/1_cPanel_PostgreSQL_databases_menu.png)

7. Click on the database "sisdb" (for example `rosario_sisdb`).

8. Then click on the "SQL" button and uncheck "Paginate results".

   ![phpPgAdmin SQL tab Paginate results](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/4_phpPgAdmin_SQL_tab.png)


9. Now, go back to where you extracted RosarioSIS files. Double click on the `rosariosis.sql` file to open it. Press `CTRL` + `A` to select all its content. Press `CTRL` + `C` to copy it.

10. Now, go back to the "SQL" tab in phpPgAdmin. Paste the `rosariosis.sql` file content in the textarea box by pressing `CTRL` + `V`. Then click the "Execute" button.

   ![phpPgAdmin SQL tab Paste rosariosis.sql](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/5_phpPgAdmin_SQL_tab.png)


## Generate the configuration file

5. Now, go back to where you extracted RosarioSIS files. Rename the `config.inc.sample.php` file to `config.inc.php`.


6. Open the `config.inc.php` file and edit as follows (replace the database name, user and password with your own):

   ```php
   $DatabaseUsername = 'rosario_sisuser';
   
   $DatabasePassword = 'YOUR_CHOSEN_PASSWORD';
   
   $DatabaseName = 'rosario_sisdb';
   
   // Optional: activate other languages; here, for Spanish & French:
   $RosarioLocales = array( 'en_US.utf8', 'es_ES.utf8', 'fr_FR.utf8' );
   ```

7. Save the `config.inc.php` file

Note: For other configuration options, you may refer to the [INSTALL](https://github.com/francoisjacquet/rosariosis/blob/mobile/INSTALL#L33) file.




## Create subdomain

1. Go to **cPanel**

2. Enter the **Subdomains**.

   ![cPanel Subdomains](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/6_cPanel_Domains_menu.png)

3. Create a subdomain named "rosariosis". And note down the "Document root" (here, it is `~/public_html/rosariosis`). Click "Create".

   ![cPanel Create subdomain](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/7_cPanel_Create_subdomain.png)

4. Your RosarioSIS URL will later be accessed like this: `http://rosariosis.yourdomain.com/`


## Upload RosarioSIS

1. Go to **cPanel**

2. Enter the **File Manager** and select the right document root in the popup.

   ![cPanel File Manager](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/8_cPanel_File_Manager.png)

3. Click the "Upload" button. Then, in the new "Upload Files" window, select the `rosariosis-xxx.zip` archive. Go back to the file manager when the upload is complete.

   ![File Manager Upload button](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/9_File_Manager_Upload_button.png)

   ![Upload Files](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/10_Upload_Files.png)

4. Select the archive and click the "Extract button". Then click the "Extract File(s)" button.

   ![File Manager Archive Extract button](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/11_File_Manager_Archive_Extract_button.png)

   ![File Manager Archive Extract Files](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/12_File_Manager_Archive_Extract_Files.png)

5. Refresh and enter the `rosariosis-xxx/` folder. Click the "Select All" button.

   ![File Manager Select All](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/13_File_manager_Select_all.png)

6. Now, click the "Move File" button and enter the document root path where we want to move the files (here, it is `~/public_html/rosariosis`). Click "Move File(s)".

   ![File Manager Move Files](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/14_File_Manager_Move_Files.png)

7. Go back to our document root by clicking on the "Up one level" button.

8. Click the "Upload" button and then, in the new "Upload Files" window, select the `config.inc.php` file we have edited earlier.

   ![File Manager Upload button](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/9_File_Manager_Upload_button.png)

   ![Upload Files](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/10_Upload_Files.png)




## Enter RosarioSIS

Access RosarioSIS at `http://rosariosis.yourdomain.com/`

If you experience the following **error**: `permission denied for relation config`

![RosarioSIS SQL relation config error](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/15_RosarioSIS_SQL_relation_config_error.png)

1. Go to **cPanel**.

2. Enter **PostgreSQL Databases**.

   ![PostgreSQL Databases](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/1_cPanel_PostgreSQL_databases_menu.png)

3. Then, in the "Add a User to a Database" section, select our `rosario_sisuser` user and our `rosario_sisdb` database. Click "Submit".

   ![cPanel_Add_user_to_PostgreSQL_database](http://www.rosariosis.org/wp-content/uploads/2016/10/cpanel-tutorial/16_cPanel_Add_user_to_PostgreSQL_database.png)


Errors, blank screen? Troubleshoot issues by going to `http://rosariosis.yourdomain.com/diagnostic.php`

Login with username `admin` and password `admin`.

Enjoy!




You can continue with the [Quick Setup Guide](http://www.rosariosis.org/quick-setup-guide/).