# Talk to the developers
At the moment, autoreduction is an opt-in service and you should have a discussion with the development team if you would like to use autoreduction for your instrument data.

# Reduction script
## reduce_vars.py
It is possible to define some additional variables for scripts that can be used during reduction and altered via the web interface. These should be defined in the `//isis/NDX.../user/script/autoreduction/reduce_vars.py` file. This file has the following format:

```
standard_vars = {
    'perform corrections': False,
    'reduction option': "Default value"
}

advanced_vars = {
    'crop range': [100, 10000]
}

variable_help = {
  'standard_vars': {'do_absorb_corrections' : "Do you want corrections on?",
                    'reduction option' : "message to explain option - this is displayed in the webapp"},
  'advanced_vars': {'crop range' : "advanced settings are handled in a separate section"}
}
```


## reduce.py
In order to reduce your data you must have a reduction script written in python. This script should be called `reduce.py` and should be placed in the `user/scripts/autoreduction/` directory in the ISIS data archive. Below are examples of the sections you need. A full example script can be found [here](https://github.com/ISISScientificComputing/autoreduce/wiki/Example-reduction-script).

#### Imports
All your imports should be done at the top of the file. These can include, python packages, mantid packages and the reduce_vars we defined in the above section.

```
# import standard python packages
import os
import sys

# import mantid packages
from mantid.simpleapi import (Rebin, ReductionAlgorithm, SaveNexusProcessed)

# import reduce_vars
import reduce_vars as params
```

#### Validate
The first function you define should validate that the files and directories you require exist. This should include all files and directories and if any can not be found an exception should be raised. Below is an example of how this should look.

```
def validate(input_file, output_dir):
   required_files = [input_file, "path/to/calibration/file", ... ]
   required_dirs = [output_dir]
   for file_path in required_files:
      if not os.path.isfile(file_path):
         raise RuntimeError("Could not locate file: {}".format(file_path)
   for directory in required_dirs:
      if not os.path.isdir(directory):
         raise RuntimeError("Could not locate directory: {}".format(directory)
```

#### Main
This function should call the validate function to check inputs and then perform reduction steps. This function must take an `input_file` and `output_dir` as parameters and these should both be validated in the `validate` function.

```
def main(input_file, output_dir):
   # validate
   validate(input_file, output_dir)
   # Perform reduction
   reduced_workspace = ReductionAlgorithm(input_file, ...)
   # Save output
   SaveNexusProcessed(reduced_worksapce, output_dir)
```

If you have any difficulty please get in touch and we'll be happy to help 