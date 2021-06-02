# Preparation
You need to install [Docker](https://docs.docker.com/get-docker). For best & easiest experience I recommend you either use Linux or Mac, although the Windows WSL2 backend should work OK, with perhaps the occasional running out of memory.

# VSCode extensions
Go to the Extensions tab (Ctrl+Shift+X by default), there should be some recommended extensions from the workspace. The most important one you need is `pylance`, but checkout [the full extensions.json](https://github.com/ISISScientificComputing/autoreduce/blob/master/.vscode/extensions.json) if they are not recommended automatically.

Despite the next steps using Docker, you don't need any Docker extensions. 

# VSCode tasks
A lot of the next steps require you to know what VSCode tasks are and how to run them, check out the official [VSCode tasks documentation](https://code.visualstudio.com/docs/editor/tasks#_custom-tasks) to see what each field is used for. You will not be adding new tasks, but using our already existing ones, that can be [found here](https://github.com/ISISScientificComputing/autoreduce/blob/master/.vscode/tasks.json).

To run a task you need to find the `Run task` command in the `Terminal` menu. This also shows the keyboard shortcut for it: 

![image](https://user-images.githubusercontent.com/9135965/115706491-9f071d00-a365-11eb-8fb4-5121f50e3236.png)

Small caveat is that the first time you run a task it you'll get this window - you need to check "Remember my choice for this task" and click `Debug Anyway`:
![image](https://user-images.githubusercontent.com/9135965/115702339-b68fd700-a360-11eb-91e0-b9f3e552f468.png)

This is caused due to the Docker task getting detached from VSCode and running in the background. Usually the `postDebugTask` will close the container, but it may sometimes be left running.

# First steps | Debugging preparations
Open the `autoreduce.code-workspace` from VSCode via File > Open Workspace. Once the workspace loads it will attempt to automatically start the `autoreduction/dev` container via the `Run Autoreduce container` task. The instance remains open in a new shell which stays for the session, or until the container is closed/killed, and allows you direct access inside it.

If it fails, consult the error and the [Common Errors](https://github.com/ISISScientificComputing/autoreduce/wiki/Just-Use-VSCode-&-Docker#common-issues) at the bottom of this page. 

You can rerun the container using the same task `Run Autoreduce container`. 

## Migrate the credentials and database
This can be done via running the `Migrate all` task from `autoreduce-frontend`. It will migrate the credentials and then the database.

Both the credentials and the database file is migrated into `~/.autoreduce`, specifically `~/.autoreduce/credentials.ini` and `~/.autoreduce/dev/sqlite3.db`.

### Migrating credentials only
Run the `Migrate credentials` task.

### Migrating the database with fixtures
Run the `Migrate database (with fixtures)` task. This migrates the database and installs some fixtures (superuser, run statuses, etc) that make development a bit easier.

### Migrating a clean database
In some cases you may want a clean database, without any fixtures (e.g. if you are cloning the production DB). For that the `Migrate database (clean)` task can be run.

### Resetting the database
Because the whole database is stored in the `sqlite3.db` file, resetting everything is as simple as deleting or renaming the `~/.autoreduce/dev/sqlite3.db` file, and migrating again.

## Starting ActiveMQ
If you are planning on submitting any runs to be reduced you will need to also start the ActiveMQ instance with the task `Start ActiveMQ Docker daemon`.

If you are not sure - skip this step for now.

# Running the debugging
That's all you need - you are ready to start debugging. Go to the "Run and Debug" tab next (Ctrl + Shift + D by default):

![image](https://user-images.githubusercontent.com/9135965/115738897-624b1e00-a385-11eb-8827-792e516c67c1.png)

Running and attaching the debugger is done via a different task for each part:
- Queue Processor - `Queue Processor Docker Attach` launch task.
- Web App - `Webapp Docker Attach` launch task.
- `pytest` tests with Django and Selenium:
  - Start the `Run Selenium Docker daemon` task.
  - Then run the `pytest django Docker Attach` launch task.
  - To debug visually: 
    - Open `~/.autoreduce/config.json` and change the line `"run_headless": true`. If the file doesn't exist run the tests once first.
    - [Forward the port](https://code.visualstudio.com/docs/remote/ssh#_temporarily-forwarding-a-port) 7900 from VSCode
    - Go to http://localhost:7900, click `Connect` and enter the password `secret`. Details on why this works can be found [in the Selenium Docker README](https://github.com/SeleniumHQ/docker-selenium#using-your-browser-no-vnc-client-is-needed)

# Debugging a reduce.py script and `queue_processor/reduction`
This is slightly more involved as a large part of the reduction in `queue_processor/reduction` is executed in a subprocess, which is not being debugged by default. For now we don't have a single start task that can set up the whole thing.

To fully debug the reduction you need to:
1. Start the queue processor, either with `Queue Processor Docker Attach` or without a debugger. It doesn't matter as we need to debug the child process that runs the actual reduction.
2. Add a `debugpy` attach in `queue_processor/reduction/service.py::reduce`. Example of how that looks:
```
import debugpy
print('Waiting for client')
debugpy.listen(5700)
debugpy.wait_for_client()
debugpy.breakpoint()
```
3. Start a VSCode Python attach to port 5700
4. You should now be able to step through the whole reduction, including going into the `reduce.py` script

## Common issues
### There's nothing at http://localhost:7900
You need to manually port forward 7900 in VSCode.

### I don't see the browser after going to http://localhost:7900
Check that `WebApp/autoreduce_webapp/selenium_tests/config.json` is set to `"run_headless": false`. This should not be committed or it will break the unit tests.

### Every 2nd/3rd/etc run shows up in queue processor output
Check the output of `docker ps` - you may have some stray queue processor consumers connected that are processing the message before the one you are debugging gets to. ActiveMQ goes around in a round-robin style so you may be seeing every 2nd/3rd/etc runs depending on how many leftover consumers there are.

### Common errors
#### Container with name <....name...> already exists
You need to delete the container with that name using:
```
docker rm <....name...>
```

#### Container with name <....name...> is already running
```
docker kill <....name...>
```

#### Port #### is already being used / not free
The debugging uses 2 ports:
- 5678 for the queue processor
- 5679 for the web app

If the container for either of those has not been killed properly it will not free the port. In this case just manually `docker kill` the one that is taken.
