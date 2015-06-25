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
**Attribute explanation check: ** [[here|LVM Attributes Explained#vg_attr]] 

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
**Sample output**: '-wi-a----'  
**Attribute explanation check: **
[here](LVM Attributes Explained#lv_attr)

***

<a name="has_lv_snapshot"></a>
### Check if Logical Volume has snapshot
```
lvm.has_lv_snapshot('volume_group_name', 'logical_volume_name')
```
**Returns:** True or False

***

<a name="is_snapshot"></a>
### Check if Logical Volume is snapshot
```
lvm.is_snapshot('volume_group_name', 'logical_volume_name')
```
**Returns:** True or False

***

<a name="is_lv_in_use"></a>
### Check if Logical Volume is in use (for example - it is mounted or opened)
```
lvm.is_lv_in_use('volume_group_name', 'logical_volume_name')
```
**Returns:** True or False

***

<a name="create_lv"></a>
### Create Logical Volume
```
lvm.create_lv('volume_group_name', 'logical_volume_name', 'logical_volume_size_in_bytes')
```
**Returns:** True or False

***

<a name="create_snapshot"></a>
### Create snapshot of Logical Volume
```
lvm.create_snapshot('volume_group_name', 'logical_volume_name', 'snapshot_name', 'snapshot_size_in_bytes')
```
**Returns:** True or False

***

<a name="delete_snapshot"></a>
### Delete snapshot of Logical Volume
```
lvm.delete_snapshot('volume_group_name', 'snapshot_name')
```
**Returns:** True or False

***

<a name="delete_lv"></a>
### Delete Logical Volume
```
lvm.delete_lv('volume_group_name', 'logical_volume_name')
```
**Returns:** True or False

***


All data are kept in 3 arrays of dictionaries (all sizes are in bytes):  
**pv_dict** - contains all data about Physical Volumes on sytem  
**vg_dict** - contains all data about Volume Groups on sytem  
**lv_dict** - contains all data about Logical Volumes on sytem  