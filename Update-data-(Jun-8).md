### Update application code

Go to project directory created on [installation](https://github.com/kiote/housing_survey/wiki/Installation-process) step. Let's say it's ahsdata directory (all commands runs from your host machine):

    cd ahsdata
    cd housing_survey
    git pull

### Important note

All further commands are running under vagrant shell, so you need to ```vagrant ssh``` from ansible-django-stack dir first. After follow the same instructions as [here](https://github.com/kiote/housing_survey/wiki/import%20data#activate-python-environment) to activate Python environment.

### Update packages

We have some new packages onboard, so you have to run:

    pip install -r requirements.txt

If you have troubles with installing new requirements, try to install newest version of numpy separately with

    pip install --upgrade numpy

Then try to install pandas:

    pip install pandas

And run 

    pip install -r requirements.txt

again, all requirements should be satisfied.  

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

From MySQL console for any table add: export_year_2013 = 1 AND export_year_2011 = 1

For example:

    select * from ahs_newhouse where export_year_2013 = 1 AND export_year_2011 = 1 limit 1;

### Check result

Run mysql shell. For example, with 

    python manage.py dbshell

select database with

    set housing_survey;

check count for newhouse (or any other table) with

    select count(*) from ahs_newhouse;

Result should be the same as described [here in Row Count section](https://github.com/kiote/housing_survey/blob/master/docs/2013.md#newhouse) 