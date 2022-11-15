# Car Auto Parking System

## Group Members

Mohamed Mohamed 900182267

Nada El-Shenawy 900182782

Nehal Fooda

Karen Khafagy 900170445


## Abstract
The field of automotive systems engineering's auto parking assistant systems is fresh and extremely promising. Driving is becoming increasingly difficult as congestion in modern cities increases. These methods are essential for any driver to discover a suitable parking space or to park in a small space without damaging his car or the nearby cars. The use of auto parking assistance devices could improve parking conditions overall. Additionally, a system like this can be quite helpful for elderly, disabled people and drivers who have limited mobility. The development of such systems is consequently a highly desirable project because the use of auto parking aid systems may boost parking safety.

## Motivation 
The problem we are trying to tackle is the struggle people face when parking their cars. Other than trying to find an empty parking spot, the driver will then try to imagine whether or not their car will fit in this specific spot. After that, they will start to position the car correctly to begin reversing into the parking space to finally park. Throughout this whole process, there are other cars that have been blocked by this person trying to park. In addition, for beginners especially, crashing the car into a parked car is a high possibility. Therefore, parking assistance mechanisms were introduced. such as parking sensors, rear cameras and finally auto parking. Auto parking is the ultimate solution for this issue, as it optimizes the whole parking process and alleviates the stress and responsibility off of the vehicle driver. Although parking sensors and cameras are very common now, only a few car manufacturers have implemented the auto-parking feature. 

## Proposed Project Description
The main objective of the project is to automate vehicle parking. This can be implemented using the Nucleo STM32L432KC microcontroller and sensors. To be more specific, we will use infrared sensors to be able to detect the location of the parking space, as well as the dimensions of the space. This will be used to determine whether or not a certain parking space is of suitable size for the vehicle. If the space is suitable, the vehicle would automatically stop searching for an empty space and would start parking in that space. We will use a bluetooth connection to communicate with the vehicle from a mobile phone. This communication will only be used when the vehicle is entering the parking garage. When entering the garage, we will send a command “start.” This will alert the vehicle that they have entered the parking garage and therefore should start looking for a parking spot. This command will trigger auto parking mode. 

## Features
1. Detecting parking spaces on the right and left sides of the car. 
2. Determining whether a parking space would fit the car or not. 
3. Detecting whether the parking space would fit the car when parallel parked, or perpendicular. 
4. Parallel and perpendicular parking without any external interference. 

## Design & Implementation

### Hardware requirements
| Component | Description | Operation | Configuration | Reason for Use | Photo |
| --------------- | --------------- | --------------- |--------------- | --------------- | --------------- |
| Nucleo STM32L432KC | Microcontroller | It is an ARM cortex M4 based MCU. It reads the sensor's data and provides control based on these data. | Registers configured through code with respect to the datasheet. | To control a specific function in an embedded system. | |
| Digilent IR Proximity Sensors | Infrared Sensor | It detects the presence of an object by emitting a beam of infrared light. It consists of an IR LED that emits, and a light detector for the detection of reflection. | Configured through code with respect to the datasheet. | Detecting the size and location of the parking space |
| Dagu Motor Controller, Car and Battery | Robotic car | It is a 4-wheel-drive chassis with independent suspension for each of its spiked wheels. Each wheel is connected to a DC motor for 4-wheel-drive operation. | Dagu controller will be connected to the microcontroller, which will send commands to it. | Dagu car will simulate our project’s functionality on a smaller-scale. |
| Bluetooth Device | Bluetooth connector | It is designed for establishing short-range wireless data communication between two microcontrollers or systems. | Receive commands through UART | Connect to phone to get command “start”|
| Connector wires | Generic | - | - | To connect the components |
| USB Cable | Generic | - | - | To connect the microcontoller to the PC |

![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.st.com%2Fen%2Fevaluation-tools%2Fnucleo-l432kc.html&psig=AOvVaw00Fnt4rtK_5_BVE6r3Lqk8&ust=1668603772582000&source=images&cd=vfe&ved=0CBAQjRxqFwoTCOCJncufsPsCFQAAAAAdAAAAABAD)

### Software Requirements
* **STMCubeMX**

Through a step-by-step procedure, STM32CubeMX is a graphical tool that facilitates easy configuration of STM32 microcontrollers and microprocessors along with the generation of the relating initialization C code for the Arm® Cortex®-M core ® Device Tree for the Arm® Cortex®-A core

* **Keil uVision IDE**

Project management, a run-time environment, build tools, source code editing, and code debugging are all combined in the Vision IDE into one efficient environment. uVision is simple to use and speeds up the design of embedded applications.


### Initial System Design


### States

## References
https://create.arduino.cc/projecthub/Techatronic/automatic-car-parking-system-project-using-arduino-ba2cb8