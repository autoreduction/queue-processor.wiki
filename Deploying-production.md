### autoreduce-frontend
- Make sure the desired webapp package is published on https://pypi.org/project/autoreduce-frontend/#history
- Check that the version matches between `autoreduce-frontend/setup.py` and `autoreduce-frontend/container/webapp.D`
- Publish the package either by pushing the change to master or running `make package`
- Build & publish the Docker container in `autoreduce-containers` via `make webapp`
- Run the Ansible playbook - `playbooks/webapp/deploy.yml` to deploy it on the production hosts