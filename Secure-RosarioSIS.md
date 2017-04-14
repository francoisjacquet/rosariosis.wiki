This article aims at giving security hints for RosarioSIS.

## PostgreSQL database

Instead of creating the RosarioSIS database with the default _postgres_ user, first create a user that can login and create database. Then login with that user and create the RosarioSIS database so that the RosarioSIS user is its owner. So in case your RosarioSIS user password is discovered, the whole PostgreSQL server is not compromised.

If you have succesfully installed RosarioSIS on your production server:

## Version number

Here is the list of files which contain the version number of RosarioSIS, in case you would like to hide it:

* [CHANGES.md](https://github.com/francoisjacquet/rosariosis/blob/mobile/CHANGES.md)
* [COPYRIGHT](https://github.com/francoisjacquet/rosariosis/blob/mobile/COPYRIGHT#L3)
* [INSTALL.md](https://github.com/francoisjacquet/rosariosis/blob/mobile/INSTALL.md)
* [WHATSNEW.md](https://github.com/francoisjacquet/rosariosis/blob/mobile/WHATS_NEW.md)
* [Warehouse.php](https://github.com/francoisjacquet/rosariosis/blob/mobile/Warehouse.php#L18)
* [rosariosis.sql](https://github.com/francoisjacquet/rosariosis/blob/mobile/rosariosis.sql#L3510)

Be careful when you update RosarioSIS. If you overwrite the files, the above files will be accessible again!


Change the usernames and passwords of the default set of users (_admin_, _teacher_, _student_, _parent_) and adopt a [password policy](https://www.sans.org/security-resources/policies/Password_Policy.pdf).

## php.ini

Here are some `php.ini` directives that can be modified for session security:

<pre>
; session.use_strict_mode specifies whether the module will use strict session id mode.
; If this mode is enabled, the module does not accept uninitialized session ID.
; If uninitialized session ID is sent from browser, new session ID is sent to browser.
; Applications are protected from session fixation via session adoption with strict mode.
; Defaults to 0 (disabled).
; http://php.net/manual/en/session.configuration.php#ini.session.use-strict-mode
session.use_strict_mode = 1

; http://php.net/session.hash-function
session.hash_function = sha256
</pre>

## Resources

Here is a good set of **Apache** rules to block attacks: [**5G Blacklist 2013**](http://perishablepress.com/5g-blacklist-2013/)

However, you should remove this line for RosarioSIS to work:

``
RewriteCond %{QUERY_STRING} (\\|\.\./|`|=\'$|=%27$) [NC,OR]
``

[WebSecTools](https://websectools.com/), protect your website.

[Mozilla Observatory](https://observatory.mozilla.org/), test your server security.