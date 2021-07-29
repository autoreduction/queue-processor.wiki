### autoreduce-frontend
- Make sure the desired webapp package is published on https://pypi.org/project/autoreduce-frontend/#history
- Check that the version matches in `autoreduce-frontend/container/webapp.D`
- Build the Singularity container in `autoreduce-containers` via `make webapp`
- Run the Ansible playbook - `playbooks/webapp/deploy.yml`