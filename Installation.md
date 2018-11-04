*This is for all services not included in the [requirements](https://github.com/ISISScientificComputing/autoreduce/wiki/Requirements) list.*

### Package setup
Autoreduction uses a combination of pip and a setup.py file to perform its installation. To install the service to pip (so that packages can be found) perform a pip install:
```
# from the parent directory of the git clone directory, and assume the name of the git folder is autoreduction
pip install -e autoreduction
```

### Install testings requirements (development only)
Install the testing tools for the project with:
```
pip install -r autoreduction/requirements.txt
```