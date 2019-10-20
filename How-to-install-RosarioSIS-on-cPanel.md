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


## Generate the configuration file

1. Now, go back to where you extracted RosarioSIS files. Rename the `config.inc.sample.php` file to `config.inc.php`.


2. Open the `config.inc.php` file and edit as follows (replace the database name, user and password with your own):

   ```php
   $DatabaseUsername = 'rosario_sisuser';
   
   $DatabasePassword = 'YOUR_CHOSEN_PASSWORD';
   
   $DatabaseName = 'rosario_sisdb';
   
   // Optional: activate other languages; here, for Spanish & French:
   $RosarioLocales = array( 'en_US.utf8', 'es_ES.utf8', 'fr_FR.utf8' );
   ```

3. Save the `config.inc.php` file

Note: For other configuration options, you may refer to the [INSTALL](https://gitlab.com/francoisjacquet/rosariosis/blob/mobile/INSTALL.md#L33) file.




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


## Install Database

Note: the `InstallDatabase.php` file is available since version 4.8.3. You can [download it](https://gitlab.com/francoisjacquet/rosariosis/blob/mobile/InstallDatabase.php) and upload it to your document root using the File Manager.

1. Go to the following URL `http://rosariosis.yourdomain.com/InstallDatabase.php`

2. If you get an error, please review sections related to [configuration file](#generate-the-configuration-file) and [database creation](#create-database).


## Enter RosarioSIS

Access RosarioSIS at `http://rosariosis.yourdomain.com/`

Errors, blank screen? Troubleshoot issues by going to `http://rosariosis.yourdomain.com/diagnostic.php`

Login with username `admin` and password `admin`.

Enjoy!



## Install wkhtmltopdf (optional)

This step may not work depending on your host OS. wkhtmltopdf will let you generate PDF from within RosarioSIS.

1. Download wkhtmltopdf (generic for Linux _64bits_): https://github.com/wkhtmltopdf/wkhtmltopdf/releases/download/0.12.4/wkhtmltox-0.12.4_linux-generic-amd64.tar.xz

2. Extract the `wkhtmltox-0.12.4_linux-generic-amd64.tar.xz` archive on your computer.

3. From the File Manager, click the "Upload" button and then, in the new "Upload Files" window, select the `wkhtmltox/bin/wkhtmltopdf` file.

4. Right click the `wkhtmltopdf` file and click "Change Permissions": check the "Execute" permissions for both _User_ and _Group_. Click "Change Permissions" button.

5. Select the `config.inc.php` file, click the "Edit" button.

6. Edit as follows. Replace `/home/public_html/rosariosis/wkhtmltopdf` with your actual wkhtmltopdf installation path:
```php
$wkhtmltopdfPath = '/home/public_html/rosariosis/wkhtmltopdf';
```

-----

You can continue with the [Quick Setup Guide](http://www.rosariosis.org/quick-setup-guide/).