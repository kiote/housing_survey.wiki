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

