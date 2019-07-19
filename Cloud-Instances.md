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
sudo yum update
sudo yum install git
sudo yum install python-pip
sudo yum install python-devel
sudo yum install mysql
sudo yum install openssl-devel
sudo yum install libffi-devel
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
sudo python setup.py externals -s activemq,icat,mantid
sudo python setup.py database
sudo python setup.py start
```

* Validate everything is working:
```
pytest build/tests/test_db_generation.py
pytest --cov=build --cov=monitors --cov=QueueProcessors --cov=utils --cov=WebApp/autoreduce_webapp --cov=scripts
```

## Installing the WebApp

Start by installing Apache 2 and the wsgi module:

```
sudo apt-get install apache2 libapache2-mod-wsgi
```

Add the following lines to the Apache configuration in ```/etc/apache2/apache2.conf```:

```
ServerName 172.16.114.69  # IP address of your VM
Include /home/autoreduction/autoreduction/WebApp/autoreduce_webapp/apache/apache_django_wsgi.conf
```

Then copy the wsgi configuration file template ```WebApp/autoreduce_webapp/apache/apache_django_wsgi.conf.template``` to ```WebApp/autoreduce_webapp/apache/apache_django_wsgi.conf``` and replace all the ```{0}``` entries with the base directory of your autoreduce installation.

The IP address of your VM now needs to be added to the list of allowed hosts in ```WebApp/autoreduce_webapp/autoreduce_webapp/settings.py```

Then just restart Apache using:

```
sudo service apache2 restart
```

Now the webapp is running, but you won't be able to access it using an external web browser because all ports are blocked to incoming connections. Go to the Openstack web interface at https://openstack.stfc.ac.uk and click 'Edit Security Groups' from the drop-down box next to your VM. Then remove the default security group and add the one marked 'All', this will allow ingress on all ports. Now you can visit your webapp by browsing to the IP address of your VM.

## Mounting the ISIS archive

Unfortunately, the CIFS driver is not included by default in Ubuntu Trusty, so you need to update the Linux Kernel. Do this using:

```
sudo apt-get install linux-generic
sudo reboot
``` 

Then create the directory ```/isis``` and create a file called ```/archive.creds``` with the following contents:

```
username=user
password=pass
domain=clrc
```

Enter your federal ID and password. Then some slight changes need to be made to /etc/resolv.conf. Edit the line starting 'search' to look like this:

```
search isis.cclrc.ac.uk
```

Then mount using the command:

```
mount.cifs //isis.cclrc.ac.uk/inst$/ /isis -o vers=1.0,credentials=/archive.creds
```

## Mantid Install in SL7

Installing Mantid on the Scientific Linux 7 cloud instances is complicated, so I will detail the steps I took here. Note that these may change with future alterations to the image. The first step is to copy the repository file located at http://download.mantidproject.org/redhat.html to ```/etc/yum.quattor.repos.d/isis-rhel.repo```. Replace '$releasever' with '7' everywhere it is found in the .repo file.

Then change the line starting 'reposdir' in ```/etc/yum.conf``` to read ```reposdir = /etc/yum.quattor.repos.d```.

Then set the priorities of both isis-rhel.repo and epel-7-x86_64.repo to 1 by adding the line ```priority = 1``` to each of the repository entries. Now the active version of Python needs to be slightly downgraded to satisfy the dependencies of one of the packages, type the following at the command line:

```
yum downgrade python-libs-2.7.5-69.el7_5 python-2.7.5-69.el7_5
```

Now it should be possible to install Mantid.

```
yum clean all
yum install mantid
```

Once this is done reset the configuration in yum.conf to point to ```/etc/yum.repos.d``` again. Yum has now installed an old version of numpy that will cause problems later down the line, remove it manually by typing the following:

```
rm -r /usr/lib64/python2.7/site-packages/numpy
```

Then get pip to install the latest version in the same location:

```
yum install python-pip
pip install --upgrade pip
pip install --target=/usr/lib64/python2.7/site-packages numpy
```

Now you should be ready to continue with the remaining Autoreduction installation.