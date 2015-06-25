# Usage
## Simple class instantiation
```python
#!/usr/bin/python3
from py3tools.lvm_class import LvmClass

lvm = LvmClass()
```

# Volume Group methods
### Standard methods
* [lvm.vg_exists](LvmClass methods#vg_exists) - Check if Logical Volume exists
* [lvm.get_vg_free_space](LvmClass methods#get_vg_free_space) - Get Volume Group's free space  
  
### Non-Standard methods
* [lvm.get_vg_attr](LvmClass methods#get_vg_attr) - Get Volume Group's attributes

# Logical Volume methods
### Standard methods
* [lvm.lv_exists](LvmClass methods#lv_exists) - Check if Logical Volume exists
* [lvm.has_lv_snapshot](LvmClass methods#has_lv_snapshot) - Check if Logical Volume has snapshot
* [lvm.is_snapshot](LvmClass methods#is_snapshot) - Check if Logical Volume is snapshot
* [lvm.is_lv_in_use](LvmClass methods#is_lv_in_use) - Check if Logical Volume is in use (for example - it is mounted or opened)
* [lvm.create_lv](LvmClass methods#create_lv) - Create Logical Volume
* [lvm.create_snapshot](LvmClass methods#create_snapshot) - Create snapshot of Logical Volume
* [lvm.delete_snapshot](LvmClass methods#delete_snapshot) - Delete snapshot of Logical Volume
* [lvm.delete_lv](LvmClass methods#delete_lv) - Delete Logical Volume  
  
### Non-Standard methods
* [lvm.get_lv_attr](LvmClass methods#get_lv_attr) - Get Logical Volume's attributes