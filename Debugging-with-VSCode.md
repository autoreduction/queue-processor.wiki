# Running the debugging
Go to the "Run and Debug" tab next (Ctrl + Shift + D by default):

![image](https://user-images.githubusercontent.com/9135965/138666605-f0176dd9-c400-46ee-9dc7-fe8a1ac09fa9.png)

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
#### Visually debugging selenium tests
You can attach to the Selenium container's VNC server to see the testing (very useful for debugging failed tests):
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
Check the page https://github.com/ISISScientificComputing/autoreduce/wiki/Common-Development-Errors