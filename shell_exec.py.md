**Executing shell commands with full return data** 
```python
#!/usr/bin/python3
from py3tools.shell_exec import shell_exec

(output, error_message, return_code) = shell_exec('ls -l')
```
Returns 3 variables:  
**output** - contains command output  
**error_message** - contains error message or empty string  
**return_code** - contains return code  