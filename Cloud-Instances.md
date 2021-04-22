Instructions to create your own cloud instance on the SCD cloud for use with autoreduction
#### Creating a cloud instance
* Log into the SCD cloud with your federal ID and password
* `Launch Instance`
* Fill in:
  * Details -> Instance Name = Something meaningful
  * Source -> `centos-7-nogui`
  * Flavour -> Pick something required for your use (recommend have 4GB of RAM but 2Gb should be fine)
  * Key Pair -> If not already done, you should Create a key pair, otherwise you will not be able to log in remotely
  * Click launch instance
  * Wait until the setup is complete

#### Accessing the cloud instance
```
ssh <federal-id>@<ip-address-of-instance>
```

#### Setting up Autoreduction
This should be done via the [Ansible playbooks](https://github.com/ISISScientificComputing/ansible/tree/master/playbooks). The Ansible instructions target CentOS 7, but since everything is containerised the host OS doesn't matter much. It's still recommended to use CentOS 7 as base to avoid having to change the Ansible playbooks needlessly and to make sure the machines are as identical as possible.

Depending on the type of node a different playbook is necessary:
- For a queue processor reduction worker use `queue-processors.yml`
- For a web app host use `webapp.yml`
- For an Elasticsearch host use `setup-elasticsearch.yml`
- For a database host use `database.yml`
- To install monitoring beats use `monitoring.yml`. This should be done **on all nodes**.
- If you are making yourself a development environment, probably use `queue-processors.yml` and take it from there
