How to get started accessing, visualizing and processing data. The following instructions apply to the psana cluster.

### From IPython 

After logging into pslogin.slac.stanford.edu, add the following to your `.bashrc` file:
```
export PYTHONPATH="${PYTHONPATH}:/cds/home/{path_to}/sfx_utils"
``` 
Then from the terminal, activate a psana conda environment:
```
$ source /reg/g/psdm/etc/psconda.sh -py3
```
This permits loading modules directly in IPython, e.g.: `from sfx_utils.psana_interface import *`

### From JupyterHub

Alternatively, one can open a JupyterHub instance using the LCLS-I py3 kernel from https://pswww.slac.stanford.edu/. Running the following:
```
import sys
sys.path.append("/cds/home/{path_to}/sfx_utils/sfx_utils/")
```
enables the desired modules to be conveniently imported, e.g.: `from psana_interface import *`

If this gives an error message, you will need to run this via the terminal:

```

´´´

### Miscellaneous notes about the psana nodes