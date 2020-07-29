When creating issues, you should assign labels to ensure that the correct meta data about the issue is captured in an easy to read, and searchable, format.

### Customer (ONLY 1)
[[https://github.com/ISISScientificComputing/autoreduce/blob/master/documentation/assets/label_images/customer.png]]

* The customer is who originally raised the issue
* Only use the `Project Requirement` if the issue relates directly to a requirement outlined in the business case for autoreduction.

### Area (1 OR MORE)
[[https://github.com/ISISScientificComputing/autoreduce/blob/master/documentation/assets/label_images/areas.png]]

This is the area of the project that the issue relates to. For example if the issue is to do with Testing `end_of_run_monitor.py` then it should have both the `Testing` and `Monitors` labels.
* The `Internal` label should be used to track changes relating to project setup and installation.
* The `External` should be used for issues that are not directly related to the code base such as updating a dependency on the compute node.

### Status (OPTIONAL)
[[https://github.com/ISISScientificComputing/autoreduce/blob/master/documentation/assets/label_images/status.png]]

* An issue can optionally be assigned a status to inform others of it's priority or current status.
* Prioritising issues is optionally and should normally be left as blank unless a ticket is in need of obvious attention or does not need to be looked at for a long time.
* `Review` Should be used for older issues or issues that may have been resolved by other changes. Any issues with the review label should be looked at by another developer to assess if they are still valid.

### Bug (OPTIONAL)
[[https://github.com/ISISScientificComputing/autoreduce/blob/master/documentation/assets/label_images/bug.png]]

* If it's a bug, give it the bug label.

### New Starter (OPTIONAL)
[[https://github.com/ISISScientificComputing/autoreduce/blob/master/documentation/assets/label_images/new_starter.png]]

* If the issue is easy and would be ideal for a new starter to the project, give it the new starter label


### Points (ASSIGNED AT SPRINT MEETING)
[[https://github.com/ISISScientificComputing/autoreduce/blob/master/documentation/assets/label_images/points.png]]

* Point are used to assess the time required to complete a ticket.
* Points do not relate to an exact amount of time but are instead relative to each other e.g. a 4 should take twice as long as a 2.
* Points labels are assigned during [Sprint cycle meetings](https://github.com/ISISScientificComputing/autoreduce/wiki/Sprints). Therefore, you should not add these when creating your own tickets.