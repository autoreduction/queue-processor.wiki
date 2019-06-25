## Website

Visit the [autoreduction website](http://reduce.isis.cclrc.ac.uk). You will be asked for your federal id and password to log in via the user office. Once logged in you can access all of the following via the web interface:
* View the status of runs
* Re-submit runs
* View run variables
* Find output locations of reduced data

*Note: unless you are an administrator, the only jobs visible to you are are those you have the permission to see. These permission are, for example, set automatically for successful applicants of ISIS experiments. To resolve issues with permissions, please contact the User Office: https://www.isis.stfc.ac.uk/Pages/User-Office.aspx . More specifically, instrument scientists can view jobs associated with their instruments and ISIS users all jobs they are associated with. Furthermore, the autoreduction service assists users+instrument scientists during cycles and its purpose is not to re-reduce data from old cycles. Hence the job list is periodically reset although never during a cycle (the autoreduction service could be extended to do the latter, but that is currently beyond the scope of this service).*

## CEPH
Users must access the CEPH storage cluster in order to retrieve their reduced data. This can be done in 2 different ways depending on if your instrument is supported by IDAaaS (ask your local contact if you're not sure!). Note that for the time being, you can only use these if you are on site (or using the STFC VPN) and have a federal ID. User office accounts are not currently supported (this is a planned feature that will be implemented at a later date).

#### IDAaaS
* Visit the [IDAaaS webpage](https://isis.analysis.stfc.ac.uk">https://isis.analysis.stfc.ac.uk)
* Create a new IDAaaS instance for your instrument / technique
* Follow the instructions on the [IDAaaS help page](https://isis.analysis.stfc.ac.uk/#/help) under the **Download/Upload Files** section that will walk you through the SFTP process
* Your data can be found under `/instrument/[INSTRUMENT NAME]/RBNumber/[RB NUMBER]/autoreduced/[RUN NUMBER]`

#### ISIS Compute (from a windows machine)
* If you don't have IDAaaS support for the time being you must use the ISIS Compute system for data access. 
* Download and install an SFTP client. We recommend [WINSCP](https://winscp.net/eng/download.php).
* Open your SFTP client
* Enter the following credentials:
  * Host name: **isiscompute.nd.rl.ac.uk**
  * Port: **22**
  * User name: **Your federal ID** (Do NOT include the \clrc)
  * Password: **Your federal password**
* You can save these credentials at this stage to avoid having to repeat the above steps
* Click Login
  * You may get a warning message about a potential security breach. This is nothing to worry about and is common especially if it's your first time accessing the server in a while. Simply click **Update** to continue.
* Once the client has connected to the server, you will see your files (default on the left) and the server files (default on the right)
* From here you can now copy and paste between your local files and those on CEPH
* Your data can be found under `/instrument/[INSTRUMENT NAME]/RBNumber/[RB NUMBER]/autoreduced/[RUN NUMBER]`
