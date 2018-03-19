## Pre-Cycle Checklist
### Queue and Database Machine
* Check ActiveMQ is running
* Check the MySQL Database is running
* Check the EndOfRunMonitor is running and watching the correct instruments.

### QueueProcessor Machine(s)
* Check the queue processors daemons are running with `ps aux | grep python`
  * If not then start them with `./start.sh`
* Check the reduction scripts are in the correct place

### WebApp Machine
* Test the WebApp is running correctly.

### Finally
* Submit a reduction run manually to ensure all of the components work together correctly.