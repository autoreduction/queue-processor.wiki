First, it's recommended you install [`virtualenv`](https://docs.python.org/3/library/venv.html), [`miniconda`](https://docs.conda.io/en/latest/miniconda.html) or [`mamba`](https://github.com/mamba-org/mamba) for environment management.

# Getting the code
The `autoreduce-workspace` repository contains a helper script to checkout all other relevant repositories.

It's recommended to keep all Autoreduce repositories in a subfolder, as this makes building container images faster (due to the context sent to the daemon being smaller).

```
git clone https://github.com/ISISScientificComputing/autoreduce-workspace ar
cd ar
bash runme.sh  # which will checkout all the repositories
```

# Installing Autoreduce
1. Make a new environment
2. `pip install autoreduce-frontend`
3. Use the console scripts to:
    1. Migrate the credentials: `autoreduce-creds-migrate`
    1. Migrate the database: `autoreduce-webapp-manage migrate`
    1. Load the `autoreduce-webapp-manage loaddata super_user_fixture`
        1. If the fixture is not found, provide a full path to the `autoreduce-frontend/autoreduce_frontend/autoreduce_webapp/fixtures/super_user_fixture.json` file. This is due to the fixtures not being packaged into `autoreduce_frontend` pip package. A fix for this is tracked at [AR-1432](https://autoreduce.atlassian.net/browse/AR-1432)
    1. Run the server: `autoreduce-webapp-manage runserver`
4. By default it will run into development mode, which will put logs & the SQLite3 database file at `~/.autoreduce`
5. To run ActiveMQ look at the VSCode task and run the Docker image.

# Using Mantid
If you don't want to use the Docker container you have two approaches:
- Using the system Python and installing Mantid following the relevant [installation instructions](https://download.mantidproject.org/)
  - Note: you likely won't be able to use a virtualenv as installing Mantid through the system package manager will use `/usr/bin/python3`. To use a virtualenv you will have to build Mantid from source
- Using a `conda` environment. Create a new environment based on either [scipp's mantid-framework](https://anaconda.org/scipp/mantid-framework), or [mantid's mantid-framework](https://anaconda.org/mantid/mantid-framework). I'd suggest using whichever is newer
  - Once you got Mantid installed just install the autoreduce packages into it, and it should be picked up. Note that you don't have access to any GUI features, including the easier workspace plotting.
