# Dependencies
This tool requires some HP utilities to reach hardware info.  
Use HP repository: http://downloads.linux.hp.com/downloads/ManagementComponentPack/ubuntu  
Install 3 packages: **hpacucli**, **hp-health**, **hponcfg**  

# Usage
## Import functions
```python
#!/usr/bin/python3
from py3tools.hp_server import *
```

## Get Servers Temperature
```
temp = hp_server('temperature')
```
**Returns tuple with 3 elements:**  
1. List of dictionaries  
2. Error message (if success = '')  
3. HP utility return code (if success = 0)  
  
**Sample output:**
```
(  
[  
{'threshold-c': '63', 'location': 'Processor Zone', 'current-f': '86', 'current-c': '30', 'type': 'Basic Sensor', 'status': 'Normal', 'threshold-f': '145', 'id': '1'},  
{'threshold-c': '95', 'location': 'CPU (1)', 'current-f': '73', 'current-c': '23', 'type': 'Basic Sensor', 'status': 'Normal', 'threshold-f': '203', 'id': '2'}  
], '', 0  
)
```

**Simple check temperature status of first location:**  
```
if temp[0][0]['status'] == 'Normal':
    print('OK')
else:
    print('Not OK')
```