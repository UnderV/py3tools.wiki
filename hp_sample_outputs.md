Sample outputs from HP servers:  
#FAN:  
hplog -f
```
ID     TYPE        LOCATION      STATUS  REDUNDANT FAN SPEED
 1  Var. Speed   System Board    Normal     Yes     Normal   ( 21)  
```  
**Possible values:**  
STATUS -> Normal, Absent or Failed  
REDUNDANT -> Yes, No or N/A  
FAN -> Normal, Low, High or Unknown  

#Tepmerature:  
hplog -t
```
ID     TYPE        LOCATION      STATUS    CURRENT  THRESHOLD
 1  Basic Sensor Processor Zone  Normal    89F/ 32C 145F/ 63C  
```  
**Possible values:**  
STATUS -> Normal or Failed  
 
======
**ML350 G6 (hplog -t)**
```
ID     TYPE        LOCATION      STATUS    CURRENT  THRESHOLD
 1  Basic Sensor Ambient         Normal    64F/ 18C 107F/ 42C
 2  Basic Sensor CPU (1)         Normal   104F/ 40C 179F/ 82C
 3  Basic Sensor CPU (2)         Normal   104F/ 40C 179F/ 82C
 4  Basic Sensor Memory Board    Normal   107F/ 42C 188F/ 87C
 5  Basic Sensor Memory Board    Normal    86F/ 30C 188F/ 87C
 6  Basic Sensor Memory Board    Normal    84F/ 29C 188F/ 87C
 7  Basic Sensor Memory Board    Normal    84F/ 29C 188F/ 87C
 8  Basic Sensor Memory Board    Normal    93F/ 34C 188F/ 87C
 9  Basic Sensor Memory Board    Normal    86F/ 30C 188F/ 87C
10  Basic Sensor Memory Board    Normal    93F/ 34C 188F/ 87C
11  Basic Sensor Memory Board    Normal   102F/ 39C 188F/ 87C
12  Basic Sensor I/O Zone        Normal   102F/ 39C 154F/ 68C
13  Basic Sensor I/O Zone        Normal   100F/ 38C 154F/ 68C
14  Basic Sensor I/O Zone        Normal    96F/ 36C 154F/ 68C
15  Basic Sensor I/O Zone        Normal    93F/ 34C 154F/ 68C
16  Basic Sensor I/O Zone        Normal    89F/ 32C 154F/ 68C
17  Basic Sensor I/O Zone        Normal    86F/ 30C 154F/ 68C
18  Basic Sensor I/O Zone        Normal    84F/ 29C 154F/ 68C
19  Basic Sensor Processor Zone  Normal    80F/ 27C 188F/ 87C
20  Basic Sensor Memory Board    Normal    86F/ 30C 188F/ 87C
21  Basic Sensor SCSI Backplane  Normal    95F/ 35C 140F/ 60C
22  Basic Sensor System Board    Normal   131F/ 55C 230F/110C
23  Basic Sensor System Board    Normal   100F/ 38C 188F/ 87C
24  Basic Sensor System Board    Normal   105F/ 41C 188F/ 87C
```  
**ML350 G6 (hplog -f)**
```
ID     TYPE        LOCATION      STATUS  REDUNDANT FAN SPEED
 1  Var. Speed   System Board    Normal     Yes     Normal   ( 21)
 2  Var. Speed   System Board    Normal     Yes     Normal   ( 21)
 3  Var. Speed   System Board    Normal     Yes     Normal   ( 21)
 4  Var. Speed   System Board    Normal     Yes     Normal   ( 21)
```  
**ML350 G6 (hplog -p)**
```
ID     TYPE        LOCATION      STATUS  REDUNDANT
 1  Standard     Pwr. Supply Bay Normal     Yes
 2  Standard     Pwr. Supply Bay Normal     Yes
```  
**DL370 G5 (hplog -t)**
```
ID     TYPE        LOCATION      STATUS    CURRENT  THRESHOLD
 1  Basic Sensor I/O Zone        Normal    86F/ 30C 134F/ 57C
 2  Basic Sensor CPU (1)         Normal    86F/ 30C 212F/100C
 3  Basic Sensor CPU (1)         Normal    86F/ 30C 212F/100C
 4  Basic Sensor Processor Zone  Normal    55F/ 13C 104F/ 40C
 5  Basic Sensor CPU (2)         Normal   ---F/---C 212F/100C
 6  Basic Sensor CPU (2)         Normal   ---F/---C 212F/100C
```  
**DL370 G5 (hplog -f)**
```
ID     TYPE        LOCATION      STATUS  REDUNDANT FAN SPEED
 1  Var. Speed   I/O Zone        Normal     Yes     Normal   ( 20)
 2  Var. Speed   Processor Zone  Normal     Yes     Normal   ( 20)
 3  Var. Speed   Processor Zone  Normal     Yes     Normal   ( 20)
 4  Var. Speed   I/O Zone        Normal     Yes     Normal   ( 20)
 5  Var. Speed   Processor Zone  Normal     Yes     Normal   ( 20)
 6  Var. Speed   Processor Zone  Normal     Yes     Normal   ( 20)
```  
**DL370 G5 (hplog -p)**
```
ID     TYPE        LOCATION      STATUS  REDUNDANT
 1  Standard     Pwr. Supply Bay Normal     Yes
 2  Standard     Pwr. Supply Bay Normal     Yes
```  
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
**DL385 G6 (hplog -p)**
```
ID     TYPE        LOCATION      STATUS  REDUNDANT
 1  Standard     Pwr. Supply Bay Normal     Yes
 2  Standard     Pwr. Supply Bay Normal     Yes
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