# Task 2.1:

# Problem Definition:

        Design a machine for industrialists to load &amp;unload manufactured goods easily and efficiently which is able to able to sense size of goods placed over it, which is semi-automatic &amp; light in weight which costs less than or equal to 5000 and weighs less than 8kg and should have a battery backup of at least 4 hours and is foldable in order to store in a compact place and must be controlled by remote.

# Task 2.2:

|   | **INPUTS** | **OUTPUTS** |
| --- | --- | --- |
| **ENERGY** | Electrical Energy | Mechanical Energy |
| **DATA** | Packed Goods | Packed Goods |
| **MATERIAL** | Information to load and unload | Goods are loaded and unloaded |

# BLACK BOX MODEL:

![](https://github.com/e-division-2019-2020-odd/Repo-03/blob/master/boxwa.png)


# Task 2.3:

# FUNCTIONS:

| 1.Sensing of goods | 5.Dispense of goods |
| --- | --- |
| 2.Picking of goods | 6.Alarm sound |
| 3.Holding of goods | 7.Acknowledge |
| 4.Moving of goods |   |

#

#

#

#

#

#


#

#

#

#

# Task 2.3.1:

# FUNCTION TREE

![](https://github.com/e-division-2019-2020-odd/Repo-03/blob/master/flow.png)
   
























Task 2.3.2:

| **SL.NO.** | **FUNCTIONS** |
| --- | --- |
| 1 | It should sense the arrival of the goods. |
| 2 | It should store the product. |
| 3 | Lifting the product. |
| 4 | Moving the product. |
| 5 | Controlling the speed of the machine. |
| 6 | Holding the product. |
| 7 | Putting down the product. |
 
|
**LOADING** |   |   |
| --- | --- | --- |
| S.no. | User action | System behavior |
| 1. | on the switch |   |
| 2. |   | Machine turn ON&#39;s |
| 3. |   | Senses the good |
|   |   |   |
| 4. |   | Machine starts moving |
| **MOVEMENTOF GOODS** |   |   |
| 5. | Commands are given to load the materials |   |
| 6. | Start loading materials &amp; items |   |
| 7. |   | Check the size of material &amp; items |
| 8. |   | If appropriate machines starts loading |
| 9. |   | If not, rejects with red light indication |
| 10. | User changes load |   |
| 11. |   | Grabs and picks the load |
| 12. |   | Moves the goods |
|   | **Unloading the materials** |   |
| 13. | Give command via remote |   |
| 14. |   | Receives &amp; processes the command |
| 15. | User gives the exact place of unloading |   |
| 16. |   | Machine receives &amp; processes the command |
| 17. |   | Machine unloads the load at required place |
| 18. |   | Machine turns off |


GLASS BOX:

![](https://github.com/e-division-2019-2020-odd/Repo-03/blob/master/GBGBG.png)












Task 2.3.3:

MORPHOLOGICAL CHART:

| FUNCTIONS | MEAN1 | MEAN2 | MEAN3 | MEAN4 |
| --- | --- | --- | --- | --- |
| 1.Sensing | IR sensor | Ultrasonic sensor | Pressure sensor | Touch sensor |
| 2.Controller | App | Remote control | Voice control | Buttons |
| 3.Grabbing device  | Hook| Claw | Electromagnet  |   |
| 4.Movement | Wheels|Belt Drive|Rollers |Caterpilar wheels |
| 5.Acknowledgement | Alarm | Beep sound | Light indication | Displaying the message |

1. ROBOTIC ARM

![](https://github.com/e-division-2019-2020-odd/Repo-03/blob/master/arm.jpeg)

*Adruino controlled
*Ultrasonic sensor
*Wheels
*Alarm
2.FORKLIFT
![](https://github.com/e-division-2019-2020-odd/Repo-03/blob/master/FORKLIFT.jpg)

*Remote control
*Pressure sensor
*Wheels
*Displaying the message


3. MINI CRANE
![](https://github.com/e-division-2019-2020-odd/Repo-03/blob/master/crane.jpeg)
*Buttons
*IR sensor
*Wheels
*Alarm with Beep sound

4.BUggy loader
![](https://github.com/e-division-2019-2020-odd/Repo-03/blob/master/buggy.jpeg)
*Remote
*Touch sensor
*Wheels
*Light indication