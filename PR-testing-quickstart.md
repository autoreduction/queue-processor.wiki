Before testing anything you will have to migrate the DB:
```
python setup.py database
```

and install the basic fixtures
```
python WebApp/autoreduce_webapp/manage.py loaddata super_user_fixture status_fixture two_runs

OR 

python setup.py fixtures
```

### Are you going to be submitting runs / reruns?

None of the rerun/configure new runs functionality is enabled without a `reduce.py` and `reduce_vars.py`. To make the required files with some sample code run:

```
mkdir -p ~/.autoreduce/dev/data-archive/NDXTestInstrument/user/scripts/autoreduction
echo 'standard_vars = {"variable1":"value1"}' > ~/.autoreduce/dev/data-archive/NDXTestInstrument/user/scripts/autoreduction/reduce_vars.py
echo 'def main(in_f, out_d): print("Hello")' > ~/.autoreduce/dev/data-archive/NDXTestInstrument/user/scripts/autoreduction/reduce.py
```

### Are you going to need the runs processed?

You will need ActiveMQ running locally, so that the queue processor can connect to it. Check the `credentials.ini` and make sure all is pointing locally, you can just use the values from the `test_credentials.ini`. To start it you need to be admin:

```
sudo python setup.py start
```



Once you've got the DB & fixtures installed you can run the queue processor & Web App, by:
- Going to `Run` tab (CTRL+SHIFT+D default keybind) in VSCode and starting the `Queue Listener` and then `Web app` - all you need to do afterwards is CTRL-click the `http://127.0.0.1:8000/` in the terminal

if not using VSCode

- Start QP with `python queue_processors/queue_processor/queue_listener.py` - this starts it without a daemon, so you will need a 2nd terminal for the webapp
- Start webapp with `python WebApp/autoreduce_webapp/manage.py runserver`
