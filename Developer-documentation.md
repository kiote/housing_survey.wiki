Here you can find most information you need to continue development of this project.

# Common information

This project has VM in purpose to be ran easily in any environment. You can find this VM [here](https://github.com/kiote/ansible-django-stack). Its Ansible and Vagrant based.

This project has structure of usual Django app. Django 1.7 and Python 2.7 used. Django admin interface can be used to check import results. Django migrations widely used to change database structure (as it's impossible to have perfect one with one try).

# [Installation](https://github.com/kiote/housing_survey/wiki/Installation-process)

# Project Structure

This project has default django-project structure, with several extra folders (see below).

### Data Files (/data)

There are several files, which helps this app to work:

#### File with columns and datatypes (/data/columns)

This file describes all columns and corresponding datatypes for those columns to generate Newhouse model.

```
data/columns/generated/newhouse.gen
```

generated data fields with python-like syntax.
This generated data then being copied and pasted to Newhouse model.

#### Initial data files (/data/initial)

Contains seed data for django-app, which creates admin user.
Default login to admin interface is ```admin``` with password ```pass```

#### Non-git files (/data/non-git)

Original data files, see [Import data](https://github.com/kiote/housing_survey/wiki/Import-Data#download-csv-files) section

#### Sample files (/data/sample)

```
data/sample/puf2013/newhouse.csv
```

contains small part of original AHS data, for unit-tests.

### Datatype files (/datatype)

This directory contains data-saving logic for each model. 
There are two main classes here:

1) AbstractDatatype, who reads csv files and setting type of column, depending of data inside of this column;

2) DataSaver, who reads csv files and save it to model's fields.

# Project dataflow

* Download original data files from [AHS](http://www.census.gov/programs-surveys/ahs.html)

    Use bin/import.py to download CSV-files, import.py simply calls ```Downloader``` model and it's ```download``` method. ```Downloader``` downloads all files (archives) from AHS, which listed in it's ```files``` array. It has simple logic with checking if file were already downloaded before. Also Downloader unpacking (un-archives) all downloaded files and renames them to follow common naming rules.

    Run with 

    ```(shell)
    export PYTHONPATH="/webapps/housing_survey/:$PYTHONPATH"
    python bin/import.py
    ```

* Parse original data files and generate Django-models

    Use bin/create.py to generate Django-models. This script has two arrays inside: with years (2011, 2013) and with names of all data files downloaded. It calls ```AbstractDatatype``` to parse files and save data to MySQL table. It saves column descriptions, parsed from file, to MySQL table named ```ahs_service_datatype```.

    Run with 

    ```(shell)
    export PYTHONPATH="/webapps/housing_survey/:$PYTHONPATH"
    python bin/create.py
    ```

* Load original data from CSV-files to MySQL database through Django models

    Use bin/load_data.py to load data. This script has two arrays inside: with years (2011, 2013) and with names of all data files downloaded. It calls ```Datasaver(year, file).fill_model_by_csv_data()``` for every year and file listed in it's arrays with years and files

    Run with 
 
    ```(shell)
    export PYTHONPATH="/webapps/housing_survey/:$PYTHONPATH"
    python bin/load_data.py
    ```

# Add new year to be processed

Now we have years down to 1997. Before this year AHS has completely different file structure for data.

If you need to add new year which is earlier than 1997, you need to do following:

## 1. Load VM

Follow instructions under [run VM section](https://github.com/kiote/housing_survey/wiki/Installation-process#run-vm)

## 2. Add new year to YEARS array

You can find this array [here](https://github.com/kiote/housing_survey/blob/master/bin/initializers/data.py)

## 3. Download new year's AHS archives

Just run 

    cd /webapps/housing_survey/housing-survey
    bin/import.py

## 4. Parsing and generating models

To generate file with "django-like" types you should start with [determiner](https://github.com/kiote/housing_survey/blob/master/datatype/determiner/models.py#L9) models. Now this models are coupled with multiple-files structure, which AHS has at 1997 and further.

If you want to process more ancient years, you should change this model.

## 5. Creating django app

Now application has separate app for every AHS table. If you want to add new table to be processed, you need to 

    python manage.py startapp new_table_name

Also you need to activate this table in housing_survey/settings.py

## 6. Running migrations

Now you should have generated on step 4 file with django-datatypes ready to be placed to your new model, generated on step 5. Just copy all fields from *.gen file to new model file and run migrations with:

    python manage.py makemigrations
    python manage.py migrate

## 7. Load data from CSV to MySQL

To load data for years < 1997 you need to change [saver model](https://github.com/kiote/housing_survey/blob/master/datatype/saver/models.py), which for now also working with multiple-files structure.

My suggestion is you probably should change only [this array](https://github.com/kiote/housing_survey/blob/master/bin/initializers/data.py#L3) and paste there your single file.

After your changes run data loader itself:

    bin/load_data.py

## 8. Check result

Check result with 

    bin/check.py