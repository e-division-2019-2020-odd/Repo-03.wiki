_**Conceptual design**_

## **1.**WEIGHTS ASSIGNED TO PRIORITIZED OBJECTIVES****

| Objectives |  Weightage |
| --- | --- |
| sensing ability |     7 |
| Efficiency |    9 |
| Light in weight |    4 |
| Semi-automatic |    5 |
|   |   |



## **2.**PUGH CHART****

| objectives | Robotic arm | forklift | Minicrane | Buggy loader |
| --- | --- | --- | --- | --- |
| Sensing ability | ++ | + | Datum | \_ \_ |
| Efficiency | + | ++ | Datum | \_ |
| Light in weight | + | \_ | Datum | ++ |
| Semi-automatic | \_ | \_ | Datum | + |
| +score | 27 | 25 | 0 | 13 |
| -score | -1 | -9 | 0 | -23 |
| total | 26 | 16 | 0 | -10 |

## **3.**JUSTIFICATIONS OF PUGH CHART****

| design 1 | objective | Score given | Justification |
| --- | --- | --- | --- |
|  | Sensing ability | ++ | Robotic arm is has very excellent sensing ability it can sense the inputs given through aurdino |
|   | Efficiency | + | Robotic arm is efficient enough to perform the work assigned to it. |
|   | Light in weight | + | Robotic arm is also light in weight which can weigh almost 2kg |
|   | Semi-automatic | - | As it includes less human intervention it is less efficient |



| Design 2 | objective | Score given | Justification |
| --- | --- | --- | --- |
|  | Sensing ability | + | Forklift can also the input given through aurduino |
|   | Efficiency | ++ | Forklift is very efficient in carrying out the work given |
|   | Light in weight | - | Forklift can weight up to 2.5kg |
|   | Semi automatic | - | Forklift includes only 33% of human intervention |

**DESIGN 3**

| **OBJECTIVES** | **SCORE GIVEN** | **JUSTIFICATION** |
| --- | --- | --- |
| LOCOMOTIVE | 0 | DATUM |
| WIRELESS | 0| DATUM |
| RUGGED | 0| DATUM |
| APPEARANCE |0 | DATUM |
| USER FRIENDLY | 0 | DATUM |

| Design no | objectives | Score given | justification |
| --- | --- | --- | --- |
| 4 | Sensing ability | \_ \_ | Buggy  loader is not good at sensing as it is not made up of any sensors |
|   | Efficiency | - | Les efficient when compared to other designs |
|   | Light in weight | ++ | It has less about 1.5kg |
|   | Semi automatic | + | It has about 80% of human intervention. |

# PRODUCT ARCHITECTURE
## **4. SELECTED DESIGN\**
*ROBOTIC ARM
![](https://github.com/e-division-2019-2020-odd/Repo-03/blob/master/arm.jpeg)


**## 5. CLUSTERING OF SUB-SYSTEMS**
![](https://github.com/e-division-2019-2020-odd/Repo-03/blob/master/CLUSTRUING.png)

## ** 6.**IDENTIFIED LIST OF SUB-SYSTEMS****

1. Control unit.

2. Locomotive unit

3. Moving unit.

4. Dispensing unit

## **7. FUNCTIONAL TREE V/S COMPONENT HIERARCHY**


![](https://github.com/e-division-2019-2020-odd/Repo-03/blob/master/Untitled.png)




## ** 8. **SYSTEM INTERACTION DETAILS****

### **CONTROL UNIT :**

| **Control unit** | **Input** | **Locomotive unit** | **Moving unit** |
| --- | --- | --- | --- |
|   | Material | no | no |
|   | Data | yes | no |
|   | Energy | no | no |
|   | Spatial arrangement | no | no |

JUSTIFICATION:-

1. Control unit sends input data in the form of Bluetooth signal for actuation in response with locomotory unit.(DATA)
2. Display unit displays the total count of boxes in response to control unit.(DATA)

### **LOCOMOTIVE UNIT :**

| **Locomotive unit** | **Input** | **Control unit** | **Moving unit** |
| --- | --- | --- | --- |
|   | Material | no| no |
|   | Data | yes | yes|
|   | Energy | no | yes |
|   | Spatial arrangement | no | yes |

JUSTIFICATION:-

1. Locomotory unit responses the input data provided by control unit for actuation.(DATA)
2. Locomotory unit sends data in response to load and unload the object.(DATA)
3. Energy is transferred from locomotive to pick and place unit in order to achieve arm movement.(ENERGY)
4. Pick and place robot is longitudinally aligned to locomotive unit.(SPATIAL ARRANGEMENT)

### **MOVING UNIT :**

| **Moving unit** | **Input** | **Control unit** | **Locomotive unit** |
| --- | --- | --- | --- |
|   | Material | no | no |
|   | Data | no | yes |
|   | Energy | no | yes |
|   | Spatial arrangement | no | yes |

JUSTIFICATION:-

1. Moving unit receives data to load and unload the boxes in response to locomotory unit.(DATA)
2. Energy is transferred from locomotive to load and unload unit in order to achieve arm movement.(ENERGY)
3. Robotic Arm is longitudinally aligned to locomotive unit.(SPATIAL ARRANGEMENT)

