# Dependencies
This tool requires some HP utilities to reach hardware info.  
Use HP repository: http://downloads.linux.hp.com/downloads/ManagementComponentPack/ubuntu  
Install 3 packages: **hpacucli**, **hp-health**, **hponcfg**  

# Usage
## Simple class instantiation
```python
#!/usr/bin/python3
from py3tools.hp_server_class import HpServerClass

try:
    hp = HpServerClass()
except ValueError as err:
    print(err.args)
```

# Methods
* [hp.has_fan_failed](HpServerClass Methods#has_fan_failed) - Check if any FAN has failed  
* [hp.get_average_temp_c](HpServerClass Methods#get_average_temp_c) - Get average temperature in Celsius  
* [hp.get_average_temp_f](HpServerClass Methods#get_average_temp_f) - Get average temperature in Fahrenheit  
* [hp.count_installed_fans](HpServerClass Methods#count_installed_fans) - Count installed FANs  