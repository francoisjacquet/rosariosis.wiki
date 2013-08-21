If your server runs a PHP version **inferior to 5.3.2**, it is likely you will not be able to login.
To check your PHP version, you can run the _diagnostic.php_ file at the root of RosarioSIS.
The problem is situated in the _functions/Password.fnc.php_ that uses the SHA512 algorithm to encrypt passwords (see <http://php.net/crypt>).
Please not that RosarioSIS uses PHP 5.3.2+ and that this hack is should be used _for test purpose only_, not on a production environment.

A solution that has been **tested with PHP 5.1.3 and PHP 5.2** is to replace the _functions/Password.fnc.php_ with this one:
[Password.fnc.php.txt (to rename)](http://www.rosariosis.org/wp-content/uploads/2013/08/Password.fnc.php.txt)

Then, you will have to replace the encrypted password strings (search the strings beginning with $6$) in the _rosariosis.sql_ file or directly in your database:

_22UtM9NKqDtCk_ for parent

_5bCbKUqMU69dk_ for student

_22kNGGT5KloMY_ for admin

_ebTVG.bQbRHiM_ for teacher
