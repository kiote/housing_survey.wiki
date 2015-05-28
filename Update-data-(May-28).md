All commands are running under vagrant shell, so you need to vagrant ssh from ansible-django-stack dir first. After follow the same instructions as [here](https://github.com/kiote/housing_survey/wiki/import%20data#activate-python-environment) to activate Python environment.

Truncate all data first

    python manage.py shell < bin/truncate_data.py

Apply migrations:

    python manage.py migrate

Run data import again:

    python manage.py shell < bin/load_data.py