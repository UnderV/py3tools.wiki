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
