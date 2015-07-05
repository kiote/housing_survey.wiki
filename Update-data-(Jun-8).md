### Update application code

Go to project directory created on [installation](https://github.com/kiote/housing_survey/wiki/Installation-process) step. Let's say it's ahsdata directory (all commands runs from your host machine):

    cd ahsdata
    cd housing_survey
    git pull

### Lazy-way

If you won't reproduce all manual steps of data importing from csv-files to your MySQL database, you can simply download MySQL dump from [here](https://www.dropbox.com/s/2923219lwvllkep/dump.sql.zip?dl=0)

If you decided to choose "manual" method, please be really patient, cause now full cycle of data-loading could last a whole day (!)

### Important note

All further commands are running under vagrant shell, so you need to ```vagrant ssh``` from ansible-django-stack dir first. After follow the same instructions as [here](https://github.com/kiote/housing_survey/wiki/import%20data#activate-python-environment) to activate Python environment.

### Export Python path

To be able to run bin/* scripts you should export Python path with:

    export PYTHONPATH="/webapps/housing_survey/:$PYTHONPATH"

### Run migrations

Truncate all data first

    python bin/truncate_data.py

Apply migrations:

    python manage.py migrate

### Run downloader to get 2011 year files

    python bin/import.py

This can take a while as downloaded file about 1Gb.

### Run data saving from CSV to MySQL again

    python bin/load_data.py

This process could take some time, as it saves 2013 (again, because we've changed table structure) and 2011 years files. 

### Select fields, what exist in both tables

From MySQL console for any table add: field_in_2013 = 1 AND field_in_2011 = 1

For example:

    select * from ahs_newhouse where field_in_2013 = 1 AND field_in_2011 = 1 limit 1;

### Check result

You can automatically check import result with 

    python bin/check.py

this script is comparing row count in database and line count if file for every file. If numbers does not match, shows a warning. 