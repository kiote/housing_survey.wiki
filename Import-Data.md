## Download csv files

Since github can't store big files, you should run downloader (under vagrant shell, so you need to ```vagrant ssh``` from ansible-django-stack dir first):
 
 ```
 cd /webapps/housing_survey
 source bin/activate
 cd housing-survey
 python manage.py shell < bin/import.py
 ```
