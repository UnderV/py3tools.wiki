Sample outputs:  
**DL385 G6 (hplog -t)**
```
ID     TYPE        LOCATION      STATUS    CURRENT  THRESHOLD
 1  Basic Sensor Processor Zone  Normal    89F/ 32C 145F/ 63C
 2  Basic Sensor CPU (1)         Normal    78F/ 26C 203F/ 95C
 3  Basic Sensor CPU (2)         Normal   ---F/---C 203F/ 95C
 4  Basic Sensor System Board    Normal    93F/ 34C 158F/ 70C
 5  Basic Sensor Memory Board    Normal    89F/ 32C 158F/ 70C
 6  Basic Sensor Memory Board    Normal    93F/ 34C 158F/ 70C
 7  Basic Sensor Ambient         Normal    64F/ 18C 104F/ 40C
 8  Basic Sensor I/O Zone        Normal    82F/ 28C 145F/ 63C
```  
**DL385 G6 (hplog -f)**
```
ID     TYPE        LOCATION      STATUS  REDUNDANT FAN SPEED
 1  Var. Speed   System Board    Normal     Yes     Normal   ( 25)
 2  Var. Speed   System Board    Normal     Yes     Normal   ( 25)
 3  Var. Speed   System Board    Normal     Yes     Normal   ( 47)
 4  Var. Speed   System Board    Normal     Yes     Normal   ( 47)
 5  Basic Fan    System Board    Absent     N/A     Unknown
 6  Basic Fan    System Board    Absent     N/A     Unknown
```  
**DL380 G4 (hplog -t)**
```
ID     TYPE        LOCATION      STATUS    CURRENT  THRESHOLD
 1  ADM1022      Processor Zone  Normal   105F/ 41C 143F/ 62C
 2  ADM1022      CPU (1)         Normal   109F/ 43C 176F/ 80C
 3  ADM1022      I/O Zone        Normal   105F/ 41C 140F/ 60C
 4  ADM1022      CPU (2)         Normal   110F/ 43C 176F/ 80C
 5  ADM1022      Pwr. Supply Bay Normal    91F/ 33C 127F/ 53C
```  
**DL380 G4 (hplog -f)**
```
ID     TYPE        LOCATION      STATUS  REDUNDANT FAN SPEED
 1  Var. Speed   Processor Zone  Normal     Yes     Low    ( 22)
 2  Var. Speed   Processor Zone  Normal     Yes     Low    ( 22)
 3  Var. Speed   I/O Zone        Normal     Yes     Low    ( 11)
 4  Var. Speed   I/O Zone        Normal     Yes     Low    ( 11)
 5  Var. Speed   Processor Zone  Normal     Yes     Low    ( 22)
 6  Var. Speed   Processor Zone  Normal     Yes     Low    ( 22)
 7  Var. Speed   Pwr. Supply Bay Normal     Yes     Low    ( 11)
 8  Var. Speed   Pwr. Supply Bay Normal     Yes     Low    ( 11)
```