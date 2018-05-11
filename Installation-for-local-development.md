# Autoreduction Installation
This a guide on how to install the Autoreduction service for local development.

You should be able to setup a local development environment using any of Linux, Windows and Mac. 

## External project requirements
* Python 2.7 (the service has not been tried with Python 3 yet)
  * On Windows this is from: https://www.python.org/downloads/windows/
  * To install Python using the Anaconda distribution: https://www.anaconda.com/download/ 
* MySQL-server version 5.6 
  * Current we must use version 5.6 due to user creation code in test and production code
  * On Windows this is: [MySqlServer version 5.6](http://dev.mysql.com/downloads/windows/installer/5.6.html)
    * During install and Type and Networking, optionally untick 'Open Windows Firewall port for network access' 
* mysql-python compatible, which for windows is mysql-python-1.2.5
  * pip install mysql-python  (before accepting suggested pip install - check the version is correct)
  * Or Download and install [MySQL-Python](http://www.lfd.uci.edu/~gohlke/pythonlibs/4y6heurj/MySQL-python-1.2.5.win-amd64-py2.7.exe)
* Download/clone this git repository and run pip install -r requirements.txt

## Setting up for development

* Run the following lines of code:
```
# Clone repository, where you haven't already done this:
git clone https://github.com/ISISScientificComputing/autoreduce.git autoreduction

# Add the project to the python site packages
# From the directory one level up from the autoreduction code folder run
pip install -e autoreduction

cd autoreduction

# Note: if you are using vanilla python you may want to use a virtual environment before running the following
# If you do use a virtual environment use the name venv as it is in the .gitignore
pip install -r requirements.txt

# This script will move the test_settings.py file to be the setting.py files.
# Note: on windows this can be run in git bash 
./Scripts/Build/migrate_test_settings.sh
```


### WebApp setup

* Edit the settings.py in the webapp (autoreduction/WebApp/autoreduce_webapp/autoreduce_webapp/settings.py) to point to the services on the development nodes.
* Navigate to `autoreduction/WebApp/autoreduce_webapp/` and run `python manage.py runserver`
* Visit `http://127.0.0.1:8000/` in a web browser to see the webapp locally.
* If you make changes to the webapp, you will have to re-run `python manage.py runserver` for them to take affect
