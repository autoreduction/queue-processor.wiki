# Running the debugging
Go to the "Run and Debug" tab next (Ctrl + Shift + D by default):

![image](https://user-images.githubusercontent.com/9135965/115738897-624b1e00-a385-11eb-8827-792e516c67c1.png)

Running and attaching the debugger is done via a different task for each part:
- Queue Processor - `Run queue processor` launch task. If you see connection error, you have to [start ActiveMQ](https://github.com/ISISScientificComputing/autoreduce/wiki/Start-here-(getting-the-code---installation)#are-you-going-to-need-the-runs-processed)
- Web App - `Run webapp` launch task.
- `pytest` tests with Django and Selenium:
  - Selenium is used for part of the webapp testing, and it allows tests to open the webpage in a browser and automate assertions that elements are visible as expected, showing the correct text, etc.
  - Start Selenium with the `Run Selenium Docker daemon` task.
  - Then run the `pytest` launch task. If running from command line you need to pass in some environment variables: 
```
RUNNING_VIA_PYTEST=true SELENIUM_REMOTE=true DISPLAY=:1 pytest
```
  - You can also attach to the Selenium container's VNC server to see the testing (very useful for debugging failed tests):
    - Open `~/.autoreduce/config.json` and change the value of `"run_headless"` to `false`. If the file doesn't exist run the tests once first.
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

#### Port #### is already being used / not free
The debugging uses 2 ports:
- 5678 for the queue processor
- 5679 for the web app

If the container for either of those has not been killed properly it will not free the port. In this case just manually `docker kill` the one that is taken.
