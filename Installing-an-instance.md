Prerequisites
---------
Before running the setup script you should have the following installed:
* pip
* MySQL

In order to run Test-Tracker you will need mysql 5.6, if you are running an older version, the setup script will attempt to update for you.

Installation
---------
The setup script curretly supports APT and Yum based systems. We are working on OSX support. If you run into issues please email us!

clone the repository:

	git clone https://github.rackspace.com/davi6358/test-tracker

run the install script:

	./setup.bash

launch Test-Tracker:

	python manage.py runserver