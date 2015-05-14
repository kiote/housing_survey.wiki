All commands are running under vagrant shell, so you need to ```vagrant ssh``` from ansible-django-stack dir first.

## Activate Python environment
   
    cd /webapps/housing_survey
    source bin/activate
    cd housing-survey


## Download csv files

Since github can't store big files, you should run downloader:
 
 ```
 python manage.py shell < bin/import.py
 ```

## Save csv to MySQL

    python manage.py shell < bin/load_data.py
