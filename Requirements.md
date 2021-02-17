Most of the projects requirements are installed with the `setup.py` commands as you will see in the section on [setup](https://github.com/ISISScientificComputing/autoreduce/wiki/Setup). 

Below is a list of additional external requirements not yet incorporated into the project setup and therefore must be installed manually.

|  Requirement    |   Node  |               About              |  Available from | Notes |
| --------------- | ------- | -------------------------------- | --------------- | ----- |
|   Git           |   All   | Source control                   | [git](https://git-scm.com/) | |
|   Python 3.7    |   All   | Language for the project         | [python.org](https://www.python.org/downloads) | |
|MySQL-server(8.0) or MySQL-server 5.7<br />**Note: this is not required for development (only on the production server)** |  WebApp | Required to serve the Database   | [mysql-Windows](https://dev.mysql.com/downloads/windows/installer/) | For Windows:<br>During install in `Setup Type` section select 'Server only' or other option with server component. Later, in install section `Type and Networking`: optionally untick 'Open Windows Firewall port for network access'. <br>For Ubuntu simply run: `sudo apt install mysql-server libmysqlclient-dev`<br>For CentOS: `sudo yum install mariadb-devel gcc python36-devel` (this gives the `mysql_config` executable, gcc is needed for building the pip packages, and python36-devel for the Python headers) |

The project setup documentation as been tested with Windows 10, MacOSX, Ubuntu 16.04.1+, and Fedora 31. However, although the setup documentation has been tested and used in practice by different contributors to the project, when in comes to the deployment of the full Autoreduction system there is (as of this writing) one service component that is required to run on Linux, see [queue_processors](https://github.com/ISISScientificComputing/autoreduce/tree/master/queue_processors). At ISIS Neutron and Muon Source we have a development environment (which mimics the production environment), which is used as needed for testing where this cannot be done locally.
