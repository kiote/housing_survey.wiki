### Update application code

Go to project directory created on [installation](https://github.com/kiote/housing_survey/wiki/Installation-process) step. Let's say it's ahsdata directory (all commands runs from your host machine):

    cd ahsdata
    cd housing_survey
    git pull

### Important note

All further commands are running under vagrant shell, so you need to vagrant ssh from ansible-django-stack dir first. After follow the same instructions as [here](https://github.com/kiote/housing_survey/wiki/import%20data#activate-python-environment) to activate Python environment.

### Update packages

We have some new packages onboard, so you have to run:

    pip install -r requirements.txt

### Run migrations

Truncate all data first

    python manage.py shell < bin/truncate_data.py

Apply migrations:

    python manage.py migrate

### Run data import again

    python manage.py shell < bin/load_data.py