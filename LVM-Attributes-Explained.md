<a name="vg_attr"></a>
### Volume Group's attributes (6bit attribute)
1. Permissions: **(w)**riteable, **(r)**ead-only  
2. Resi**(z)**eable  
3. E**(x)**ported  
4. **(p)**artial: one or more physical volumes belonging to the volume group are missing from the system  
5. Allocation policy: **(c)**ontiguous, c**(l)**ing, **(n)**ormal, **(a)**nywhere, **(i)**nherited  
6. **(c)**lustered  
  
**NOTE:** Attributes could be more or less, depending on LVM version ( this data is based on Ubuntu 14.04)

<a name="lv_attr"></a>
### Logical Volume's attributes (9bit attribute)
1. Volume type: **(m)**irrored, **(M)**irrored  without  initial sync, **(o)**rigin, **(O)**rigin  with  merging  snapshot, **(r)**aid, **(R)**aid  without  initial  sync, **(s)**napshot, merging  **(S)**napshot, **(p)**vmove, **(v)**irtual, mirror or raid **(i)**mage, mirror  or  raid  **(I)**mage  out-of-sync, mirror **(l)**og   device, under  **(c)**onversion, thin **(V)**olume,
**(t)**hin pool, **(T)**hin pool data, raid or thin pool m**(e)**tadata  
2. Permissions: **(w)**riteable, **(r)**ead-only, **(R)**ead-only activation of non-read-only volume  
3. Allocation policy: **(c)**ontiguous, c**(l)**ing,  **(n)**ormal, **(a)**nywhere, **(i)**nherited  This  is capitalised if the volume is currently   locked against allocation changes, for example during pvmove(8).  
4. fixed **(m)**inor  
5. State: **(a)**ctive, **(s)**uspended, **(I)**nvalid snapshot, invalid **(S)**uspended snapshot,   snapshot **(m)**erge failed, suspended snapshot **(M)**erge  failed, mapped **(d)**evice  present without tables, mapped device present with **(i)**nactive table  
6. device **(o)**pen  
7. Target type: **(m)**irror, **(r)**aid, **(s)**napshot, **(t)**hin, **(u)**nknown, **(v)**irtual. This  groups  logical  volumes related  to the same kernel target together. So, for example, mirror images, mirror logs as well  as  mirrors themselves appear as **(m)** if they use the original device-mapper mirror kernel driver;  whereas the raid  equivalents using the md raid kernel driver all appear as **(r)**. Snapshots using the original  device-mapper  driver appear as **(s)**; whereas snapshots of thin volumes using the new thin  provisioning  driver appear as **(t)**.  
8. Newly-allocated data blocks are overwritten with blocks of **(z)**eroes before use.  
9. **(p)**artial: One or more of the Physical Volumes this Logical Volume uses is missing from the system.  
  
**NOTE:** Attributes could be more or less, depending on LVM version ( this data is based on Ubuntu 14.04)