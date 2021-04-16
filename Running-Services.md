# Apache (Windows only)
* Download [Apache](https://archive.apache.org/dist/httpd/binaries/win32/httpd-2.2.25-win32-x86-openssl-0.9.8y.msi)
* Install it with the .msi
* Download the [Mod_WSGI package for Windows](https://github-production-release-asset-2e65be.s3.amazonaws.com/15648929/da6a22d0-08a6-11e5-8a5b-0d214c853629?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20170721%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20170721T072450Z&X-Amz-Expires=300&X-Amz-Signature=487c0889d87401114b447be381ef9a03886271fd3365e8623f971bebbead5518&X-Amz-SignedHeaders=host&actor_id=14982322&response-content-disposition=attachment%3B%20filename%3Dmod_wsgi-windows-4.4.12.tar.gz&response-content-type=application%2Foctet-stream) to be able to link the Django app up to the Apache server.
  * Get the 32 bit version of the mod_wsgi and place it in Apache2.2/modules. 

* Edit httpd.conf to include the mod_wsgi library by adding the following line in the 'LoadModule' section:
```
LoadModule wsgi_module modules/mod_wsgi-py27-VC9.so
```

* Run the `generate_apache_wsgi.py` file supplying a command line argument of the root project directory e.g.
`python Webapp/autoreduce_webapp/apache/generate_apache_wsgi.py C:\autoreduction`

* Add `Include /path/to/git/repo/WebApp/autoreduce_webapp/apache/apache_django_wsgi.conf` to the `/apache/install/location/conf/httd.conf` file to ensure the django assets are discovered and served.

* Start Apache as either a service or just through the command line by running ```httpd.exe``` found in Apache2.2/bin/httpd.exe.

# Run Detection (windows instructions)
* Open the `Task Scheduler` application from the windows start menu  as Administrator
* Create a new task
* Name the service something sensible (we suggest autoreduction-ingest)
* Check `Run whether user is logged on or not` option
* Add a new trigger to repeat every minute
* Add a new action:
  * Program/Script: `C:\Python37\python.exe` (the location of your python executable)
  * Add arguments(optional): `C:\autoreduction\monitors\run_detection.py` (location of run_detection script)
* Click okay and the service should start running every minute

If this service fails to start, debug it using the windows `Event viewer`. you should see any errors caused by starting the service under `Windows Logs > Application`

# ISIS data archive mount (Linux only)
*Note: Staff arriving from outside of ISIS will need to be granted access to the archive - please contact c.m.moreton-smith@stfc.ac.uk*

Create a credentials file with `/archive.creds` and add the following lines to the file (but replace the fake details with your real credentials). Leave `isis` as the domain:
```
username=user
password=pass
domain=isis
```

Create the mount location:  
```
mkdir /isis
```
 
Add the following line to the bottom of the `/etc/fstab` file:
```
//isis.cclrc.ac.uk/inst$/       /isis      cifs   _netdev,rw,credentials=/archive.creds,iocharset=utf8,soft, 0 0
```

Then, as root, use the following command to update from fstab and add the ISIS mount to the autoreduce machine:
```
mount -a
```

If there are issues with mounting, ensure that `cifs-utils` is installed / updated and the credentials are correct. If these problems persist check with the project manager who will contact IT service desk if required.

*Note:  The `/archive/` directory is required for mantid to be able to access the data archive.*
