## Queues
* Start both of the QueueProcessors on the linux node using the `QueueProcessor/restart.sh`
* Use `ps aux | grep python` to validate that both of these services have started.
* Use the manual submission script `scripts/manual_submission_script/manual_submission.py` to check that data can be sent through from every instrument.
* Check the database to validate that the runs all made it to the database