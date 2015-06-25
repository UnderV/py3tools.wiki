**Simple way to operate with LVM (all size values are in bytes)** 

# Usage
## Simple class instantiation
```python
#!/usr/bin/python3
from py3tools.lvm_class import LvmClass

lvm = LvmClass()
```

# Methods to work with Volume Group
* [lvm.vg_exists](LvmClass methods#vg_exists) - Check if Logical Volume exists
* [lvm.get_vg_free_space](LvmClass methods#get_vg_free_space) - Get Volume Group's free space
* [lvm.get_vg_attr](LvmClass methods#get_vg_attr) - Get Volume Group's attributes

# Methods to work with Logical Volume
