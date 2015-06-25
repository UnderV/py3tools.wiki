<a name="vg_exists" href="LVMMethods#vg_exists">#</a> Check if Volume Group exists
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