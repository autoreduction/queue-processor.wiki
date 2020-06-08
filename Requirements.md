Some project requirements are installed with the `setup.py` commands as you will see in the section on [setup](https://github.com/ISISScientificComputing/autoreduce/wiki/Setup). Below is a list of additional external requirements not yet incorporated into the project setup and therefore must be installed manually.

|  Requirement    |   Node  |               About              |  Available from | Notes |
| --------------- | ------- | -------------------------------- | --------------- | ----- |
|   Git           |   All   | Source control                   | [git](https://git-scm.com/) | |
|   Python 3.6    |   All   | Language for the project         | [python.org](https://www.python.org/downloads) | |
|MySQL-server(8.0)|  WebApp | Required to serve the Database   | [mysql](https://dev.mysql.com/downloads/windows/installer/) | During install in `Setup Type` section select 'Server only' or other option with server component. Later, in install section `Type and Networking`: optionally untick 'Open Windows Firewall port for network access' |
|   mysql-python  | QueueProcessor | Required to allow python to access MySQL | 1. [windows](https://www.lfd.uci.edu/~gohlke/pythonlibs/#mysql-python) 2. Linux: `sudo apt-get install mysql-server libmysqlclient-dev` | Will no longer be required once DJango ORM changes made|
