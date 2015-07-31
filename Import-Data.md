In case you don't want to use current dump and want to obtain your own dump, created with project's code, you need to follow steps below.

All commands are running under vagrant shell, so you need to ```vagrant ssh``` from ansible-django-stack dir first.

## Activate Python environment
   
    cd /webapps/housing_survey
    source bin/activate
    cd housing-survey
    export PYTHONPATH="/webapps/housing_survey/:$PYTHONPATH"


# Populating with data

* Download original data files from [AHS](http://www.census.gov/programs-surveys/ahs.html)

    Use bin/import.py to download CSV-files, import.py simply calls ```Downloader``` model and it's ```download``` method. ```Downloader``` downloads all files (archives) from AHS, which listed in it's ```files``` array. It has simple logic with checking if file were already downloaded before. Also Downloader unpacking (un-archives) all downloaded files and renames them to follow common naming rules.

        bin/import.py

* Parse original data files and generate Django-models

    Use bin/create.py to generate Django-models. This script has two arrays inside: with years (2011, 2013) and with names of all data files downloaded. It calls ```AbstractDatatype``` to parse files and save data to MySQL table. It saves column descriptions, parsed from file, to MySQL table named ```ahs_service_datatype```.

        bin/create.py
    
* Load original data from CSV-files to MySQL database through Django models

    Use bin/load_data.py to load data. This script has two arrays inside: with years (2011, 2013) and with names of all data files downloaded. It calls ```Datasaver(year, file).fill_model_by_csv_data()``` for every year and file listed in it's arrays with years and files

        bin/load_data.py
    
Both download and save processes could be pretty long, but as a result you should get populated with data MySQL database

## Connect to MySQL

    mysql -uahs -p12345

Inside of mysql session:

    use housing_survey;

And perform any query you need.