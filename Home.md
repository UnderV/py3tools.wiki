## shell_exec example:
```python
#!/usr/bin/python3
from py3tools.shell_exec import shell_exec

(output, error_message, return_code) = shell_exec('ls -l')
```
Returns 3 variables:  
**output** - contains command output  
**error_message** - contains error message or empty string  
**return_code** - contains return code  

## LvmClass example:
```python
#!/usr/bin/python3
from py3tools.lvm_class import LvmClass

lvm = LvmClass()
print(lvm.vg_exists('vg_name'))
```
All data are kept in 3 arrays of dictionaries (all sizes are in bytes):  
**pv_dict** - contains all data about Physical Volumes on sytem  
**vg_dict** - contains all data about Volume Groups on sytem  
**lv_dict** - contains all data about Logical Volumes on sytem  
