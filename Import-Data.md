All commands are running under vagrant shell, so you need to ```vagrant ssh``` from ansible-django-stack dir first.

## Activate Python environment
   
    cd /webapps/housing_survey
    source bin/activate
    cd housing-survey
    export PYTHONPATH="/webapps/housing_survey/:$PYTHONPATH"


## Download csv files

Since github can't store big files, you should run downloader:
 
 ```
 python manage.py shell < bin/import.py
 ```

## Save csv to MySQL

    python manage.py shell < bin/load_data.py

Both download and save processes could be pretty long, but as a result you should get ready-to-work-with MySQL database

## Connect to MySQL

    mysql -uahs -p12345

Inside of mysql session:

    use housing_survey;

And perform any query you need.