1. Get [Docker](https://docs.docker.com/get-docker). For best & easiest experience I recommend you either use Linux or Mac, although the Windows WSL2 backend should also have OK support.
2. Clone the repository and open the folder with VSCode.

# VSCode tasks
A lot of the next steps require you to know what VSCode tasks are and how to run them, check out the official [VSCode tasks documentation](https://code.visualstudio.com/docs/editor/tasks#_custom-tasks) to see what each field is used for. You will not be adding new tasks, but using our already existing ones, that can be [found here](https://github.com/ISISScientificComputing/autoreduce/blob/master/.vscode/tasks.json).

To run a task you need to find the `Run task` command in the `Terminal` menu. This also shows the keyboard shortcut for it (the one of the picture may not be the default shortcut!): 

![image](https://user-images.githubusercontent.com/9135965/115706491-9f071d00-a365-11eb-8fb4-5121f50e3236.png)

# Debugging the Web App
## Migrating the database
Before being able to debug the Web App you need to migrate the database. This can be done by running the `Migrate database (with fixtures via setup.py)` task. This migrates the database and installs some fixtures (superuser, run statuses, etc) that make development a bit easier. When the command ends you will find a `sqlite3.db` file in the repository. This is where the database data is stored.

### Migrating a clean database
In some cases you may want a clean database, without any fixtures (e.g. if you are cloning the production DB). For that the `Migrate database (clean via manage.py)` task can be run.

### Resetting the database
Because the whole database is stored in the `sqlite3.db` file, resetting everything is as simple as deleting or renaming the `sqlite3.db` file, and migrating again.

## Running the debugging

# Debugging the Queue Processor
# Running pytest
# Running pytest Django