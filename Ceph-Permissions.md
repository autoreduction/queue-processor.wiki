Permissions on the Ceph 'RB' directories are set by the ICAT proposal ingestion code that runs every hour. The program reads a table in ICAT called 'InvestigationUser' that links users to investigations, this information is then transferred to two destinations: The federal Active Directory and a JSON file called excitations.txt. The following instruments are managed using this system, although it could easily be extended to include additional instruments:

* IMAT
* LARMOR
* LET
* MAPS
* MARI
* MERLIN
* MUSR
* SANS2D
* WISH

Members of the experiment team are inserted into an Active Directory group named after the experiment RB number. This group has permissions to write and read the contents of the experiment RB folder. There is an additional group for each instrument that contains the instrument scientists who are allowed to write and read all RB folders for their instrument.

The ICAT investigation users table is populated using information from the User Office SharePoint and Visits System.