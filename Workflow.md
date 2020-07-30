When developing with the autoreduction code base, be sure to follow these steps:
1. Create a new [issues](https://github.com/ISISScientificComputing/autoreduce/wiki/Issues), or find an existing issue, and assign yourself to it
2. `git checkout master` and `git fetch -p` then `git pull` recent changes to ensure your local is up to date.
3. Create a branch from master called `<issue_number>-short-description` e.g. `git checkout -b 123-implement-validation`
4. Push your work up regularly to your feature branch to ensure you don't lose any progress
5. Make use of `git commit -a` to amend commits when appropriate (this helps to keep the git history clean and understandable)
6. Once you are happy with your changes, create a [pull request](https://github.com/ISISScientificComputing/autoreduce/wiki/Pull-Requests)
7. Ensure that your pull request passes travis and code coverage builds
8. Resolve any review comments with a reviewer
9. Once the reviewer is happy they will merge your branch and close the issue

It might also be useful to know about the autoreduction [release branch](https://github.com/ISISScientificComputing/autoreduce/wiki/Release-Branch)