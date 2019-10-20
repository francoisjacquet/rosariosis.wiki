Once RosarioSIS is installed on your computer.

0. Check existing translations: [`locale/REFERENCE.md`](https://gitlab.com/francoisjacquet/rosariosis/blob/mobile/locale/REFERENCE.md)

![Poedit icon](https://upload.wikimedia.org/wikipedia/commons/thumb/8/80/Poedit_1.5_icon.svg/210px-Poedit_1.5_icon.svg.png)

1. Download and install [Poedit](http://www.poedit.net/index.php).

2. Open Poedit and click _Create new translation_.

3. Open the `rosariosis.po` file of an existing translation under the `locale/` folder, or the `rosariosis.pot` file in the `locale/en_US.utf8/LC_MESSAGES/` folder.

4. Select the language for your translation.

5. Save the new `rosariosis.po` translation file under the `locale/` folder. You should create 2 sub-folders following this template (example for _Spanish_ translation):
``
locale/es_ES.utf8/LC_MESSAGES/rosariosis.po
``

6. You can start translating.


**Note**: the bubble icon on the left side of a string indicates there is a _Comment_, generally containing the context or meaning of the original string.

Please consider these rules when translating: RosarioSIS contains education related vocabulary. Please try to always translate a term the same way. For example, in spanish, _grade_ could be translated to _nota_ or _calificación_. Please choose one of the two terms to keep consistency. Also, please leave HTML tags (``<b></b> <i></i> <BR />``), PHP variables (``$variable``) and type specifiers (decimal number ``%d``, string ``%s``) untouched!


Activating your translation in RosarioSIS
-----------------------------------------

Once your translation is ready, to have the flag of your translation show up on the login screen:

1. Add the locale name to the `config.inc.php` file (_es_ES.utf8_ is the folder containing the Spanish translation):

``
$RosarioLocales = array('en_US.utf8', 'es_ES.utf8');
``

2. Add your country flag image to the `locale/` folder:

``
locale/es_ES.utf8/flag.png
``

You will find more flags here: http://www.customicondesign.com/free-icons/flag-icon-set/all-in-one-country-flag-icon-set/


Translate help texts
--------------------

The English help texts, contained in the [`Help_en.php`](https://gitlab.com/francoisjacquet/rosariosis/blob/mobile/Help_en.php) file can be translated too. Open the [`help.pot`](https://gitlab.com/francoisjacquet/rosariosis/tree/mobile/locale/en_US.utf8/LC_MESSAGES) file or an existing `help.po` file in your `locale/` folder with Poedit.

The inline help should now display help texts in your language. Please keep HTML tags untouched (``<p></p> <i></i>``).


Submit your translation to the RosarioSIS project
-------------------------------------------------

Once your translation is ready, you can share it to the RosarioSIS community.

1. Check you have the latest RosarioSIS version installed: https://gitlab.com/francoisjacquet/rosariosis/releases

2. New strings may have been added. After upgrading RosarioSIS, _Update_ your translation with Poedit and translate new strings.

3. Send your files (`rosariosis.po`, `rosariosis.mo`, flag image) along with the locale code to https://www.rosariosis.org/ or open a [Merge Request](https://docs.gitlab.com/ee/gitlab-basics/add-merge-request.html) on GitLab.