How to get started accessing, visualizing and processing data.

The following instructions apply to the psana cluster. After logging into pslogin.slac.stanford.edu, add the following to your `.bashrc` file:
```
export PYTHONPATH="${PYTHONPATH}:/cds/home/{path_to}/sfx_utils"
``` 
Alternatively, one can open a JupyterHub instance from https://pswww.slac.stanford.edu/ and include the following:
```
import sys
sys.path.append("/cds/home/{path_to}/sfx_utils/sfx_utils/")
```
so that the desired modules can be conveniently improted, e.g.: `from run_diagnostics import *`