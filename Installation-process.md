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

## Activate Python environment and add PYTHONPATH

To be able to run Python command inside of VM you should activate environment and set PYTHONPATH with:

    source /webapps/housing_survey/bin/activate
    export PYTHONPATH="/webapps/housing_survey/:$PYTHONPATH"

### Troubleshooting

#### Previous version of VM exists

If you have this VM initialized previously, you could get this error:

    Stderr: VBoxManage: error: Could not rename the directory '/Users/{your_user_name}/VirtualBox VMs/ansible-django-stack_default_1431593470357_41449' to '/Users/{your_user_name}/VirtualBox VMs/HousingSurvey' to save the settings file (VERR_ALREADY_EXISTS) 

Then you simply should remove previous folder with:

    rm -rf /Users/{your_user_name}/VirtualBox\ VMs/HousingSurvey

And run

    vagrant up

#### Stuck on [db | launch mysql_secure_installation] step

Just stop process with Ctrl+C and run it again with

    vagrant provision

again

## Populate database with data

See [import data](import data)
