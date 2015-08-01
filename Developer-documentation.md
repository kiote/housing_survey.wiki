Here you can find most information you need to continue development of this project.

# Common information

This project has VM in purpose to be run easily in any environment. You can find this VM [here](https://github.com/kiote/ansible-django-stack). Its Ansible and Vagrant based.

This project has structure of usual Django app. Django 1.7 and Python 2.7 used. Django admin interface can be used to check import results. Django migrations widely used to change database structure (as it's impossible to have perfect one with one try).

Topics:

* [Installation](https://github.com/kiote/housing_survey/wiki/Installation-process)



# Add new year to be processed

The last year in current stage is 2013, if you need to add more recent year, follow this steps:

## 1. Load VM

Follow instructions under [run VM section](https://github.com/kiote/housing_survey/wiki/Installation-process#run-vm), also you need to [activate Python environment](https://github.com/kiote/housing_survey/wiki/Installation-process#activate-python-environment-and-add-pythonpath)

## 2. Add new year to YEARS array

You can find this array [here](https://github.com/kiote/housing_survey/blob/master/bin/initializers/data.py#L6)

## 3. Download new year's AHS archives

To download archives, run

    cd /webapps/housing_survey/housing-survey
    bin/import.py

Troubleshooting: In case on this step you have "file not found error". 

Sometimes a name of ahs-data archive follows different patterns, so you could probably need to add new year to a list of exclusions here: https://github.com/kiote/housing_survey/blob/master/downloader/remote.py

## 4. Parse and generate data-fields

From year to year list of the fields for every table slightly changes. Also type of particular field could change. So you need to run field-datatype generation script for year you just added.

To not re-generate datatypes for all years, you should leave only one (new one) year in YEARS array. You can skip this step, but then whole process will be much longer.

    bin/create.py

## 5. Copy changed fields from *.gen files to models

As a result of step 4 you will get some files changed under ```data/columns/generated/``` directory. You should copy content of each file to it's corresponding model (e.g. content from file named ```homim.gen``` should be placed to model named ```homimp/models.py```.

## 6. Run migrations

Now your models could be slightly changed, so you need to run migrations with:

    python manage.py makemigrations
    python manage.py migrate

Word of warning: sometimes migrations turn to infinity time on database with data, so you can try to run migrations on empty database. After this you should populate your database with data from the very beginning: https://github.com/kiote/housing_survey/wiki/Import-Data

## 7. Load data from CSV to MySQL

When all migrations are implemented run data loader itself:

    bin/load_data.py

## 8. Check result

Check result with 

    bin/check.py