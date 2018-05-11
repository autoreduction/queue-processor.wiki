# Autoreduction Installation
This a guide on how to install the Autoreduction service for local development.

## WebApp Machine
If using vanilla Python 2.7 from https://www.python.org/downloads/windows/
* Download and install Python 2.7 (32 bit) from: https://www.python.org/downloads/windows/
* Add c:\Python27 to the PATH environmental variable.
* Download and install MySqlServer version 5.6: http://dev.mysql.com/downloads/windows/installer/5.6.html (this specific version is needed, because of user creation) 
* Download and install MySQL-Python from: http://www.lfd.uci.edu/~gohlke/pythonlibs/4y6heurj/MySQL-python-1.2.5.win-amd64-py2.7.exe
* run pip install requirements.txt

### Install the WebApp

Copy across the files for the WebApp and then edit the settings.py and apache/apache_django_wsgi such that they have the correct configuration. If you are using the [UOWS login page](https://users.facilities.rl.ac.uk/auth/Login.aspx?ReturnUrl=/auth/Login.aspx) then you will probably need to add a certficate so that Apache and Django trust the site. To do this, get the certificate from [here](https://fitbawebdev.isis.cclrc.ac.uk:8181/UserOfficeWebService/UserOfficeWebService?wsdl) and place it on the WebApp machine. Then, add its directory to the settings.py file. This will ensure that the connection is trusted.
