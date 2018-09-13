Very basic example of a reduce.py script
```
import os
import sys
from mantid.simpleapi import (Load, Rebin, SaveNexus)
sys.path.append("/isis/NDXTEST/user/scripts/autoreduction")
import reduce_vars as params


def validate(input_file, output_dir):
   required_files = [input_file]
   required_directories = [output_dir]
   for file in required_files:
      if not os.path.isfile(file):
         raise RuntimeError("File not found: {}".format(file))
   for dir in required_directories:
      if not os.path.isdir(dir):
         raise RuntimeError("Dir not found: {}".format(dir))


def main(input_file, output_dir):
   validate(input_file, output_dir)
   workspace = Load(input_file)
   # use rebin params defined in reduce_vars
   workspace = Rebin(workspace, params['rebin'])
   SaveNexus(workspace, output_dir)
```
