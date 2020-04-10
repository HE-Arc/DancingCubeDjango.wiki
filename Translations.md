# Translations

Translations for multi language website is handled by Django. Everything about it can be read in the documentation : https://docs.djangoproject.com/en/3.0/topics/i18n/translation/

tldr for developpers:
1. To create or update a file of translations, use the command *makemessage*. Example with french language: ``` django-admin makemessage -l fr ```. It will automatically create the *django.po* file and his folders in the [locale](https://github.com/HE-Arc/DancingCubeDjango/tree/dev/locale) folder. [More infos](https://docs.djangoproject.com/en/3.0/topics/i18n/translation/#message-files)
2. Whenever you finished to translate every strings in the *django.po* file, you'll have to compile it in a new file (*django.mo*) with the *compilemessages* command. (``` django-admin compilemessages ```). [More infos](https://docs.djangoproject.com/en/3.0/topics/i18n/translation/#compiling-message-files)
3. Finally, after compiling the *django.mo* file, do not forget to re run the server (``` py manage.py runserver ```)
* in a template (html page), whenever you want to include some text that will be translated, you have to include ``` {% load i18n %} ```, even in templates that extend from other templates which have already loaded the i18n tag. ([doc ref](https://docs.djangoproject.com/en/3.0/topics/i18n/translation/#internationalization-in-template-code)). Example in our [nav template](https://github.com/HE-Arc/DancingCubeDjango/blob/dev/dancingcubeapp/templates/dancingcubeapp/nav.html).
* To add a comment for the translators: [in a script file](https://docs.djangoproject.com/en/3.0/topics/i18n/translation/#comments-for-translators) or [in a template](https://docs.djangoproject.com/en/3.0/topics/i18n/translation/#comments-for-translators-in-templates). Example in our [nav template](https://github.com/HE-Arc/DancingCubeDjango/blob/dev/dancingcubeapp/templates/dancingcubeapp/nav.html).
* Django handle URL patterns too (*mywebsite.com/fr/...* or *mywebsite.com/en/...*). More informations [in the doc](https://docs.djangoproject.com/en/3.0/topics/i18n/translation/#module-django.conf.urls.i18n) if you want to implement it.

* An interesting section talking about [how Django discover language preferences](https://docs.djangoproject.com/en/3.0/topics/i18n/translation/#how-django-discovers-language-preference)
  * The default language of the server is set by the ```LANGUAGE_CODE``` variable, in the [settings.py](https://github.com/HE-Arc/DancingCubeDjango/blob/dev/dancingcube/settings.py) file.

All links of our examples may be broken as their location may have changed since I wrote this article.