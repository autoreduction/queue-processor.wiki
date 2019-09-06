### Smoke testing procedure
* Smoke tests should be performed on the following machines in the following order:
  1. Your local development machine
  2. Development nodes
  3. Production nodes
* Before testing on development or production message the #testing-alerts channel on slack to inform others
* Test the code for valid behaviour
* Try to break the code by giving bad inputs etc.
* Report any problems discovered against the original issue and alert the other developers

### Areas
**Before doing any of these, ensure you are using an up-to-date version of the code on master and all the settings files are for the correct node.** *Note that general must be carried out first for all smoke testing categories.*

1. [General](https://github.com/ISISScientificComputing/autoreduce/wiki/Smoke-Testing:-General)

2. [Database](https://github.com/ISISScientificComputing/autoreduce/wiki/Smoke-Testing:-Database)

3. [Queues](https://github.com/ISISScientificComputing/autoreduce/wiki/Smoke-Testing:-Queues)

4. [WebApp](https://github.com/ISISScientificComputing/autoreduce/wiki/Smoke-Testing:-WebApp)

5. [Monitors](https://github.com/ISISScientificComputing/autoreduce/wiki/Smoke-Testing:-Monitors)

