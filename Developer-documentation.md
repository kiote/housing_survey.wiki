Here you can find most information you need to continue developing this project

# Common information

This project has VM in purpose to be ran easily in any environment. You can find this VM [here](https://github.com/kiote/ansible-django-stack). Its Ansible and Vagrant based.

This project has structure of usual Django app. Django 1.7 and Python 2.7 used. Django admin interface can be used to check import results. Django migrations widely used to change database structure (as it's impossible to have perfect one with one try).

# Installation process

## Requirements

- Git
- Python - should be in your system already
- [Ansible](http://docs.ansible.com/intro_installation.html)
- [Vagrant](http://www.vagrantup.com/downloads.html)
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

## Project directory

Create Project dir anywhere you prefer:

    mkdir ahsdata

## Clone projects

    cd ahsdata
    git clone git@github.com:kiote/housing_survey.git
    git clone git@github.com:kiote/ansible-django-stack.git

## Run VM

    cd ansible-django-stack
    vagrant up

### Troubleshooting

If you have this VM initialized previously, you could get this error:

    Stderr: VBoxManage: error: Could not rename the directory '/Users/{your_user_name}/VirtualBox VMs/ansible-django-stack_default_1431593470357_41449' to '/Users/{your_user_name}/VirtualBox VMs/HousingSurvey' to save the settings file (VERR_ALREADY_EXISTS) 

Then you simply should remove previous folder with:

    rm -rf /Users/{your_user_name}/VirtualBox\ VMs/HousingSurvey

And run

    vagrant up

again

# Import data

Since github can't store big files, you should run downloader (under vagrant shell, so you need to ```vagrant ssh``` from ansible-django-stack dir first):
 
 ```
 cd /webapps/housing_survey
 source bin/activate
 cd housing-survey
 python manage.py shell < bin/import.py
 ```

# Project Structure

This project has default django-project structure, with several extra folders (see below).

### Data Files (/data)

There are several files, which helps this app to work:

#### File with columns and datatypes (/data/columns)

Contains auto-generated files for each table, this files should not be manually edited.

```
data/columns/newhouse.csv
```

This file describes all columns and corresponding datatypes for those columns to generate Newhouse model.

```
data/columns/generated/newhouse.gen
```

generated (data fields with python-like syntax).
This generated data then being copied and pasted to Newhouse model.

#### Initial data files (/data/initial)

Contains seed data for django-app, which creates admin user.
Default login to admin interface is ```admin``` with password ```pass```

#### Non-git files (/data/non-git)

Original data files, see [Import data](https://github.com/kiote/housing_survey#import-data) section

#### Sample files (/data/sample)

```
data/sample/puf2013/newhouse.csv
```

contains small part of original AHS data, for unit-tests.

### Datatype files (/datatype)

This directory contains data-saving logic for each model. 
Every class here has AbstractDatatype as a parent. 

Abstract datatype class responsible to all csv-related operations:
- reading csv files and setting type of column, depending of data inside of this column;
- reading csv files and save it to model's fields.