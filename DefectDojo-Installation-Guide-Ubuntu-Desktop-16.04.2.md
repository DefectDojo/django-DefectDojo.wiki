## Clean Install
This guide shows how to install DefectDojo on a brand new Ubuntu Desktop 16.04.2 install.

## Initial packages
We need `git` in order to clone the repository and `mysql-server` for the database backend.

Start with `git`

```bash
    sudo apt-get install git -y
```
Then install `mysql-server`
```bash
    sudo apt-get install mysql-server -y
```
Once the `mysql-server` install is complete start the `mysql` service with 
```bash
    sudo service mysql start
```
Then secure the installation by running:
```bash
    mysql_secure_installation
```
During the `mysql_secure_install` you will be asked to provide a password for the `root` user.  Remember this password, you will be asked for it during the DefectDojo install.

This should be all you need to get DefectDojo installed.  Our `setup.bash` script will take care of the rest.

## Clone the repository
```bash
    git clone https://github.com/OWASP/django-DefectDojo.git
```
You should see something like:
```bash
    Cloning into 'django-DefectDojo'...
    remote: Counting objects: 491, done.
    remote: Compressing objects: 100% (26/26), done.
    remote: Total 491 (delta 8), reused 0 (delta 0), pack-reused 465
    Receiving objects: 100% (491/491), 1.28 MiB | 1.34 MiB/s, done.
    Resolving deltas: 100% (224/224), done.
    Checking connectivity... done.
```

Change into the newly created `django-DefectDojo` directory:
```bash
    cd django-DefectDojo/
```

## Run the `setup.bash` script
This script will:

1. Install all the operating system packages needed

1. Prompt for database connection information and create the necessary table

1. Install all python packages needed

1. Either `makemigrations` and `migrate` or `syncdb` depending on Django version installed.

1. Provide you with the commands needed to complete the installation

Run the script:
```bash
    ./setup.bash
```
During the execution you will be prompted for a few items:
```bash
    MySQL user (should already exist):
```
Enter the user you created or `root` if you used `mysql_secure_installation`
```bash
   Password for user:
```
Enter the password for the MySQL user you selected.
```bash
    Database name (should NOT exist):
```
Select a name for the DefectDojo database.

## All the packages
It may take some time for all the `OS` and `python` packages to be installed. As of this writing the packages for this `OS` are:

    gcc
    libssl-dev 
    python-dev 
    libmysqlclient-dev
    python-pip
    mysql-server
    nodejs-legacy
    npm

And the `python` packages are (listed in `setup.py` as well):

    'Django>=1.7',
    'MySQL-python==1.2.3',
    'Pillow==2.3.0',
    'django-secure==1.0',
    'django-tastypie==0.12.1',
    'django-tastypie-swagger',
    'gunicorn==19.1.1',
    'python-nmap==0.3.4',
    'pytz==2013.9',
    'requests==2.2.1',
    'wsgiref==0.1.2',
    'django-filter',
    'supervisor',
    'humanize',
    'django-bower'

After all the components have been installed, the `syncdb` process will prompt you to create a `superuser`:

    You have installed Django's auth system, and don't have any superusers defined.
    Would you like to create one now? (yes/no):

Answer `yes` and follow the prompts, this will be the user you will use to login to DefectDojo.

If you are not prompted, create a superuser manually:
```bash
    python manage.py createsuperuser
``` 

Once the installation is complete, you will be greeted with a success message:

    ==============================================================================

    SUCCESS! Now edit your settings.py file in the 'dojo' directory to complete the installation.

    When you're ready to start the DefectDojo server, type in this directory:
        1. python manage.py bower install
        2. python manage.py collectstatic
        3. python manage.py runserver

    Note: If git cannot connect using the git:// protocol when downloading bower artifacts, you can run the command 
    below to switch over to https://
              git config --global url."https://".insteadOf git://


We set some sane defaults for the `static`, `media` and `bower` directories, however you may want to edit their location in the `dojo/settings.py` file.  Additionally there are some personalization variables you may want to tweak.

Once you are happy with the `settings.py` entries, run:
```bash
    python manage.py bower install
```
This will install all the `css`, and `js` files that do not ship with DefectDojo but that are necessary for look and feel and behavior features of DD.

Next, run:
```bash
    python manage.py collectstatic
```
This will move the static files to the location you specified in the `settings.py` file.

Finally, run:
```bash
    python manage.py runserver
```
This will kick off the Django development server and allow you to navigate the newly created DefectDojo at `http://127.0.0.1:8000`.

To make DefectDojo accessible from a machine other than localhost, you will need to modify 'ALLOWED_HOSTS' in django-dojo/settings.py For example: ALLOWED_HOSTS = ['dojo.foobar.com'] and run
```bash
    python manage.py runserver 0.0.0.0:8000
```

***