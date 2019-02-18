### weights assigned to prioritized objectives 
OJECTIVES| WEIGHTAGE 
-|-
Accuracy|8
rugged|9
Capacity|4
Range|5
User-friendly|6
use of standard parts|7

### PUGH CHART 
Objectives|weightage|concept 1|concept 2|concept 3|concept 4
-|-|-|-|-|-
Accuracy|8|-|-|datum|+
rugged|9|+|++|datum|-
Capacity|4|0|0|datum|0
Range|5|--|++|datum|+
User-friendly|6|+|++|datum|+
use of standard parts|7|++|+|datum|--
+Score||29|47|0|19
-Score||-18|-8|0|-23
Total|-|9|39|0|-4

### justification:
design idea|objective|score given|justification
-|-|-|-
1|Accuracy|-8|Datum is equipped with sensor to dispense seed accurately in hole 
-|rugged|9|This design contains driller sensor and most importantly sensor below the bot which can easily be affected when working in rough surface
-|Capacity|0|Same capacity as datum
-|Range|-10|It is controlled by wire instead of datum which controlled tactile
-|User-friendly|6|It is user for farmer to get indication from led that read in display
-|use of standard parts|14|As this design does not contains sensor, driller and seed covering plate
|||
2|Accuracy|-8|Disk seed selector is less accurate than bucket belt selector
-|rugged|18|Caterpillar tracks give more movement than gripped wheels
-|Capacity|0|Same as datum
-|Range|10|This design is equipped with wifi and bluetooth module so this bot can be controlled by android rather than tactile as datum
-|User-friendly|12|Buzzer is more easy to indicate rather than to read in display
-|use of standard parts|7|Datum contains display , driller and sensor.
|||
3|Accuracy|-|Datum
-|rugged|-|Datum
-|Capacity|-|Datum
-|Range|-|Datum
-|User-friendly|-|Datum
-|use of standard parts|-|Datum
|||
4|Accuracy|8|This design contains selector belt which is more accurate than datum
-|rugged|-9|For movement wheels used in this bot is plane rather than datum which contains gripped wheels
-|Capacity|0|Same as datum
-|Range|5|This bot is controlled wirelessly rather than datum which is controlled tactile
-|User-friendly|6|It contains LED which is more user friendly for farmer to get indicated rather than read in diaplay
-|use of standard parts|-14|It contains solar plate and receiver antena


### Best concept selected is: Concept 2
Comparing the score from the PUGH chart. Design 2 is the most suitable Design for seed sowing.

![whatsapp image 2019-02-17 at 22 18 33 3](https://user-images.githubusercontent.com/46991241/52917249-3f3d0380-330f-11e9-8b88-892c8b5eac98.jpeg)


## PRODUCT ARCHITECTURE
### STEP1: Creation of functional system
![cap2](https://user-images.githubusercontent.com/46965218/52908624-97d4b800-329f-11e9-8849-59f1f0fae3a7.PNG)

### STEP2: Clustering of sub-functions 
![cap3](https://user-images.githubusercontent.com/46965218/52908714-34e42080-32a1-11e9-828c-50b28c171fde.PNG)

### STEP3: Components hierarchy


![new](https://user-images.githubusercontent.com/46991241/52929410-552be200-336a-11e9-9ef6-0235bed97769.PNG)


### System Interaction details table
||Subsystem-1||
|:---|:---|:---|
||Subsystem-2|Subsystem-3|
|Energy Interaction|No|No|
|Data Interaction|Yes|Yes|
|Material Interaction|No|Yes|
|Spatial Interaction|Yes|No|

Explanation:there is no energy interaction of system 1 with 2 & 3.data interaction of 1 with 2 is control of moment.data interaction of 1 with 3 is speed of motor of speed selector.spatial interaction between 1 & 2 is Rotation of wheels with 1 dof .material interaction between 1& 3 is seeds .

||Subsystem-2||
|:---|:---|:---|
||Subsystem-1|Subsystem-3|
|Energy Interaction|No|No|
|Data Interaction|Yes|Yes|
|Material Interaction|Yes|No|
|Spatial Interaction|Yes|No|

Explanation:there is no energy interaction between 2 with 1& 3.data interaction between 2 with 3& 1 is speed of bot,indication respectively.material interaction is seed.spatial interaction between 2 & 1 is the rotation of wheels with 1 dof.

||Subsystem-3||
|:---|:---|:---|
||Subsystem-1|Subsystem-2|
|Energy Interaction|No|No|
|Data Interaction|Yes|Yes|
|Material Interaction|Yes|No|
|Spatial Interaction|No|No|

Explanation: there is no energy interaction of 3 with 1 & 2,data interaction between 3 & 1 is indication of seed.data 
             interaction between 3& 2 is speed of bot,material interaction between 3 &1 is seeds.

