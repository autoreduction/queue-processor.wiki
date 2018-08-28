Autoreduction uses travis for continuous integration. You can find the travis output [here](https://travis-ci.org/ISISScientificComputing/autoreduce).
Autoreduction uses travis for:
* pylint - A linting tool designed to find static problems with code
* pytest - Run unit/system tests and generate coverage information (linked to coveralls)
* validate build process - whilst this isn't an explicit test in travis, we have to build/install autoreduction in order to test it.

The travis configuration (running instructions) can be found in the `.travis.yml` file at the top level of the repository. If you wish to make changes to the build configuration of travis try to do this in a separate issue/pull request where it makes sense to do so.

