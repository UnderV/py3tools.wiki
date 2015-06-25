# Methods to work with Volume Group

<a name="vg_exists"></a>
### Check if Volume Group exists
```
lvm.vg_exists('volume_group_name')
```
**Returns:** True or False

***

<a name="get_vg_free_space"></a>
### Get Volume Group's free space
```
get_vg_free_space('volume_group_name'):
```
**Returns:** Free space in bytes

***

<a name="get_vg_attr"></a>
### Get Volume Group's attributes
```
get_vg_attr('volume_group_name')
```
**Returns:** Attributes  
**Sample output (6 byte string)**: 'wz--n-'

***

# Methods to work with Logical Volume

<a name="lv_exists"></a>
### Check if Logical Volume exists
```
lvm.lv_exists('volume_group_name', 'logical_volume_name')
```
**Returns:** True or False

***

<a name="get_lv_attr"></a>
### Get Logical Volume's attributes
```
lvm.get_lv_attr('volume_group_name', 'logical_volume_name')
```
**Returns:** Attributes  
**Sample output (9 byte string)**: '-wi-a----'

***

<a name="has_lv_snapshot"></a>
### Check if Logical Volume has snapshot
```
lvm.has_lv_snapshot('volume_group_name', 'logical_volume_name')
```
**Returns:** True or False

***
 
is_snapshot(self, vg_name, lv_name): # Check if lv_name is snapshot  
is_lv_in_use(self, vg_name, lv_name): # Check if Logical Volume/Snapshot in use (for example - it is monted or opened)  
create_lv(self, vg_name, lv_name, lv_size): # lv_size should be in bytes  
create_snapshot(self, vg_name, lv_name, snap_name, snap_size): # snap_size should be in bytes, integer or string  
delete_snapshot(self, vg_name, lv_name): # lv_name is snapshot name  
delete_lv(self, vg_name, lv_name): # Delete Logical Volume  


All data are kept in 3 arrays of dictionaries (all sizes are in bytes):  
**pv_dict** - contains all data about Physical Volumes on sytem  
**vg_dict** - contains all data about Volume Groups on sytem  
**lv_dict** - contains all data about Logical Volumes on sytem  