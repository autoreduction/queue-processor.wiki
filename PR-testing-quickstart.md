Before testing anything you will have to migrate the DB with fixtures: Run the `Migrate database (with PR fixtures)` task, or have a look at the command it runs in `.vscode/tasks.json`

### Are you going to be submitting runs / reruns?

None of the rerun/configure new runs functionality is enabled without a `reduce.py` and `reduce_vars.py`. To make the required files with some sample code run:

```
mkdir -p ~/.autoreduce/dev/data-archive/NDXTestInstrument/user/scripts/autoreduction
echo 'standard_vars = {"variable1":"value1"}' > ~/.autoreduce/dev/data-archive/NDXTestInstrument/user/scripts/autoreduction/reduce_vars.py
echo 'def main(in_f, out_d): print("Hello")' > ~/.autoreduce/dev/data-archive/NDXTestInstrument/user/scripts/autoreduction/reduce.py
```

### Are you going to need the runs processed?

You will need [ActiveMQ running locally](https://github.com/ISISScientificComputing/autoreduce/wiki/Start-here-(getting-the-code---installation)#starting-activemq), so that the queue processor can connect to it. Check the `~/.autoreduce/credentials.ini` and make sure all is pointing locally. You can rerun the `Migrate credentials` task to overwrite it with the defaults.


Once you've got the DB & fixtures installed you can run the Queue Processor & Web App, by:
- Going to `Run` tab (CTRL+SHIFT+D default keybind) in VSCode and start the `Queue Processor Docker Attach` and `Webapp Docker Attach` tasks - all you need to do afterwards is CTRL-click the `http://127.0.0.1:8000/` in the terminal

if not using VSCode

- Start QP with `python autoreduce_qp/queue_processor/queue_listener.py` - you will need a 2nd terminal for the webapp
- Start webapp with `python autoreduce_frontend/manage.py runserver`
