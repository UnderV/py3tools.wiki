**Simple way to operate with LVM (all size values are in bytes)** 

# Usage
## Simple class instantiation
```python
#!/usr/bin/python3
from py3tools.lvm_class import LvmClass

lvm = LvmClass()
```

# Methods to work with Volume Group
lv_exists - Check if Logical Volume exists

# Methods to work with Logical Volume

<a name="vg_exists" href="Methods#vg_exists">#</a> Check if Volume Group exists
```
lvm.vg_exists('volume_group_name')
```
**Returns:** True or False

### Check if Logical Volume exists
```
lvm.lv_exists('volume_group_name', 'logical_volume_name')
```
**Returns:** True or False

### Get Volume Group's free space
```
get_vg_free_space(self, vg_name):
```
**Returns:** Free space in bytes


All data are kept in 3 arrays of dictionaries (all sizes are in bytes):  
**pv_dict** - contains all data about Physical Volumes on sytem  
**vg_dict** - contains all data about Volume Groups on sytem  
**lv_dict** - contains all data about Logical Volumes on sytem  