Instructions to create your own cloud instance on the SCD cloud for use with autoreduction
#### Creating a cloud instance
* Log into the SCD cloud with your federal ID and password
* `Launch Instance`
* Fill in:
  * Details > Instance Name = Something meaningful
  * Source > Ubuntu-Trusty-NoGui
  * Flavour > Pick something required for your use (recommend have 4GB of RAM but 2Gb should be fine)
  * Key Pair > If not already done so you should Create a key pair
  * Click launch instance
  * Wait until the setup is complete

#### Accessing the cloud instance
* ssh into cloud instance:
```
ssh <federal-id>@<ip-address-of-instance>
```

* Make yourself a super user 
```
su - <federal-id>
```


#### Setting up for autoreduction
* Linux requirements:
```
sudo apt-get update
sudo apt-get -y install gdebi git python-pip python-dev python-software-properties libmysqlclient-dev libssl-dev libffi-dev
```

* Java:
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```

* MySQL 5.7
```
wget https://dev.mysql.com/get/mysql-apt-config_0.8.10-1_all.deb
sudo gdebi mysql-apt-config_0.8.10-1_all.deb
```
  * Change mysql-server to version 5.7
  * Press `<Ok>`
```
sudo apt-get update
sudo apt-get install mysql-server
sudo mysql_upgrade
sudo service mysql restart
```

* Additional python requirements:
```
sudo pip install -U setuptools
sudo pip install cryptographyy --force-reinstall   # Might not be required?
sudo easy_install gitdb
```


#### Validating autoreduction
* Clone and install autoreduction:
```
git clone https://github.com/ISISScientificComputing/autoreduce.git autoreduction
cd autoreduction
git checkout develop
sudo pip install -e .
sudo pip install -r requirements.txt
```

* Configure test autoreduction:
```
sudo mysql -u root < build/database/test_db_setup.sql
mkdir logs
sudo python setup.py test_settings
sudo python setup.py externals -s activemq,icat
sudo python setup.py database
sudo python setup.py start
```

* Validate everything is working:
```
pytest build/tests/test_db_generation.py
pytest --cov=build --cov=monitors --cov=QueueProcessors --cov=utils --cov=WebApp/autoreduce_webapp --cov=scripts
```
