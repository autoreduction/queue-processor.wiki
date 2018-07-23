# Settings

Autoreduction uses various files called `settings.py` to set up configurations for the project. For the most part these configurations are for external services or logging locations. Currently the project has settings files in the following locations:
* `QueueProcessors/QueueProcessor/`
* `QueueProcessors/AutoreductionProcessor/`
* `scripts/ActiveMQTests/`
* `scripts/NagiosChecks/`
* `utils/`
* `WebApp/autoreduce_webapp/autoreduce_webapp/`
* `Webapp/autoreduce_webapp/autoreduce_webapp/`

### test_settings.py
Note that when you look in these locations you will not fine any `settings.py` files on a fresh clone of the repository or online. Instead you will find templates (`settings.py.template`) or (`test_settings.py`) this is because we do not want to commit sensitive information such as service logon credentials to an open source project (for obvious reasons). Because of this, `settings.py` is in our git ignore. We are currently moving to have the whole project use the `test_settings.py` format. If you see any template files, feel free to open a new issue to resolve it. These files contain settings that we can use locally in unit testing for service logons etc.  

### Using settings files
In order to get autoreduction running, the `test_settings.py` files need to be copied to `settings.py` files. The projects `setup.py`has functionality to do this. You can run: 
`python setup.py MigrateTestSettings`
If you wish to use the unit test settings then this will work out of the box. However, if you want to access the development or production environment, you will have to update these settings manually.

# Creating a fake data archive

The monitors (archive monitor and end of run monitor) require the data archive to function. It would be impractical to use the real data archive as we do not have write permission and it holds real data. As such, a tool called the `DataArchiveCreator` is available to build fake data archives. Currently this is used in the unit testing for the archive monitor. 

### Creating your own data archive
For manual testing, it may be useful to create your own data archive. You can do this with the following scripts:

**Create the directory structure**

_Ensure you replace the `/path/to/director/for/archive` with the directory you want the archive to be in_
```
from utils.test_helpers.data_archive_creator import DataArchiveCreator
file_path = `/path/to/director/for/archive`
dac = DataArchiveCreator(file_path)
dac.make_data_archive(['POLARIS','GEM','WISH'], 18, 18, 2)
```
This will create an archive with the instruments POLARIS, GEM and WISH the instruments will all have data directories for cycle 18_1 and 18_2


**Add the journal summary file**
```
dac.add_journal_file('WISH', 'WISH 123`)
```

**Add data files**
```
# This will add to the most recent cycle directory for the given instrument
dac.add_data_files_to_most_recent_cycle('GEM', ['file1.nxs', 'file2.nxs'])
# You can also add to older cycle directories
dac.add_data_files('GEM', 18, 1, ['file1.nxs', 'file2.nxs'])
```

**Deleting**
```
# Only delete data files
dac.delete_all_files()
# Delete full directory
dac.delete_archive()
```

**Helpful functions**
```
dac.get_most_recent_cycle_for_instrument('WISH')
dac.get_journal_dir_for_instrument('POLARIS')
dac.get_data_dir_for_instrument('GEM')
```
