Project setup documentation as been tested and approved for use with Windows 10, MacOSX, Ubuntu 16.04.1+, and Fedora 31

Most of the projects requirements are installed with the `setup.py` commands as you will see in the section on [setup](https://github.com/ISISScientificComputing/autoreduce/wiki/Setup). 

Below is a list of additional external requirements not yet incorporated into the project setup and therefore must be installed manually.

|  Requirement    |   Node  |               About              |  Available from | Notes |
| --------------- | ------- | -------------------------------- | --------------- | ----- |
|   Git           |   All   | Source control                   | [git](https://git-scm.com/) | |
|   Python 3.6    |   All   | Language for the project         | [python.org](https://www.python.org/downloads) | |
|MySQL-server(8.0)|  WebApp | Required to serve the Database   | [mysql](https://dev.mysql.com/downloads/windows/installer/) | During install in `Setup Type` section select 'Server only' or other option with server component. Later, in install section `Type and Networking`: optionally untick 'Open Windows Firewall port for network access' |
