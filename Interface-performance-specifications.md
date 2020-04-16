## **Subsystems identified**

1. Thread holding unit
2. Thread winding unit
3. Thread cutting unit

## **Interface performance specifications**

|**Thread holding unit**|**Thread winding unit**|**Thread cutting unit**|
|------|------|-----|
|material interaction|yes|no|
|data interaction|yes|no|
|spatial interaction|yes|no|

|**Thread winding unit**|**Thread holding unit**|**Thread cutting unit**|
|------|------|-----|
|material interaction|yes|no|
|data interaction|no|yes|
|spatial interaction|yes|no|

|**Thread cutting unit**|**Thread winding unit**|**Thread holding unit**|
|------|------|-----|
|material interaction|no|no|
|data interaction|yes|no|
|spatial interaction|no|no|


|**Thread holding unit**|**Thread winding unit**|**Thread cutting unit**|
|------|------|-----|
|material interaction|Thread is taken from holding unit and is tied to winding unit and is rotated by a dc motor |-|
|data interaction|when no of turns is input through encoder by user the dc motor rotates and winds the thread|-|
|spatial interaction|thread runs in only one direction,hence dof=1|-|


|**Thread winding unit**|**Thread holding unit**|**Thread cutting unit**|
|------|------|-----|
|material interaction|Thread|-|
|data interaction|after completion of winding thread is cut by servo motor rotating to and fro from 0 to 180 degrees|-|
|spatial interaction|Thread|-|

|**Thread cutting unit**|**Thread winding unit**|**Thread holding unit**|
|------|------|-----|
|material interaction|-|-|
|data interaction|after completion of winding thread cutting takes place by servo motor which rotates from 0 to 180 degrees|-|
|spatial interaction|-|-|
