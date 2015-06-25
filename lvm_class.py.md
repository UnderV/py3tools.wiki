**Simple way to operate with LVM (all size values are in bytes)** 

## Start 
```python
#!/usr/bin/python3
from py3tools.lvm_class import LvmClass

lvm = LvmClass()
print(lvm.vg_exists('vg_name'))
```

## Usage
Check if Volume Group exists (returns True or False):
```
lvm.vg_exists('volume_group_name')
```
Check if Logical Volume exists (returns True or False):
```
lvm.lv_exists('volume_group_name', 'logical_volume_name')
```

All data are kept in 3 arrays of dictionaries (all sizes are in bytes):  
**pv_dict** - contains all data about Physical Volumes on sytem  
**vg_dict** - contains all data about Volume Groups on sytem  
**lv_dict** - contains all data about Logical Volumes on sytem  
