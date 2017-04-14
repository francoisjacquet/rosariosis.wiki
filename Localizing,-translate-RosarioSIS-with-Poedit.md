Let's say you have RosarioSIS installed on your computer.

1. Download and install [Poedit](http://www.poedit.net/index.php).

2. Launch Poedit and Create new translation.

3. Open one of the _rosariosis.po_ files of the existing translations under the _/locale_ folder.

4. Enter the language of the translation.

5. Save the new _rosariosis.po_ translation file under the _/locale_ folder. You should create 2 sub-folders following this template (example for a spanish translation):
``
/locale/es_ES.utf8/LC_MESSAGES/rosariosis.po
``

6. Still in Poedit, open the _Catalog > Properties > Sources paths_ menu.

7. Verify the Base path is pointing to your RosarioSIS installation.

8. You can start translating.

9. Note the bubble icon on the left side of a string indicates there is a _Comment_, generally containing the context or the meaning of the original string.

10. Please consider a few rules when translating: RosarioSIS contains education related vocabulary. Please try to always translate a term the same way. For example, in spanish, _grade_ could be translated as _nota_ or _calificación_. Please choose one of the two terms to keep consistency. Also do not forget to keep the HTML tags intact (``<b></b> <i></i> <BR />``), and the PHP variables (``$variable``) and type specifiers (decimal number ``%d``, string ``%s``) too!


Activating your translation in RosarioSIS
----------------------------

Let's say you have your translation ready.

RosarioSIS, to show up the flag of your translation on the login screen needs two things:

1. Add the locale name to the _config.inc.php_ file (_es_ES.utf8_ corresponds to the folder containing the spanish translation):

``
$RosarioLocales = array('en_US.utf8', 'es_ES.utf8');
``

2. Add and rename the flag image corresponding to your translation to the folder _assets/flags/_ of RosarioSIS:

``
assets/flags/es_ES.utf8.png
``

You will find more flags at this location: http://www.customicondesign.com/free-icons/flag-icon-set/all-in-one-country-flag-icon-set/


Translate the help
----------------------------

The English help texts, contained in the file [_Help_en.php_](https://github.com/francoisjacquet/rosariosis/blob/mobile/Help_en.php) are translatable to. Simply edit the file with [Notepad++](http://notepad-plus-plus.org/) for example and translate. Then, save it following this example: for a Spanish translation, save to _Help_es.php_. Then test if the inline help is displayed in your language. Please keep the HTML tags intact (``<p></p> <i></i>``).


Submit your translation to the RosarioSIS project
----------------------------

Let's say you have your translation working and you would like to share it to the RosarioSIS community.

1. Verify you have the latest RosarioSIS version installed: https://github.com/francoisjacquet/rosariosis/releases

2. If not, maybe new strings to translate have been added since then. After installing the new version, _Update_ your translation with Poedit and translate the new strings.

3. Send the files (_rosariosis.po_, _rosariosis.mo_, the flag image) and the name of the locale to the email you will find at https://www.rosariosis.org/