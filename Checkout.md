# Checking out the code
The checkout procedure (getting the code from GitHub) is very similar in all cases with only a couple of caveats depending on which node you are working with.

## Local development (full checkout)
When working on the code base locally you should perform a full checkout of the code. This will ensure that all the code you need in order to develop for Autoreduction is pulled from GitHub. To do this performing the following steps:

```
# Clone repository
git clone https://github.com/ISISScientificComputing/autoreduce.git autoreduction
```

## Development and Production node setup (sparse checkout)
In order to reduce the amount of code on each node and make the nodes cleaner, perform a sparse checkout when setup autoreduction on a node. A sparse checkout is design to only pull the code that is required for that node. The following should be checked out for each service:
* `QueueProcessors`
  * `QueueProcessors/`
  * `utils/`
  * `setup.py`
  * `requirements.txt`
* `Webapp`
  * `Webapp/`
  * `setup.py`
  * `requirements.txt`
* `EndOfRunMonitor`
  * `EndOfRunMonitor/`
  * `utils/`
  * `setup.py`
  * `requirements.txt` 

Below is an example of how to perform a sparse checkout for the `QueueProcessors`:

```
$ mkdir queue_processors
$ cd queue_processors
$ git init
$ git remote add origin -f https://github.com/ISISScientificComputing/autoreduce.git
$ git config core.sparsecheckout true
$ echo -e "QueueProcessors/*\nsetup.py\nrequirements.txt\nutils/*" > .git/info/sparse-checkout
$ git pull origin master
```

