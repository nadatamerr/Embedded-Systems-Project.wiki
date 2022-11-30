# Car Auto Parking System

## Group Members

Mohamed Mohamed 900182267

Nada El-Shenawy 900182782

Nehal Fooda 900183495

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
| Nucleo STM32L432KC | Microcontroller | It is an ARM cortex M4 based MCU. It reads the sensor's data and provides control based on these data. | Registers configured through code with respect to the datasheet. | To control a specific function in an embedded system. | ![](https://www.st.com/bin/ecommerce/api/image.PF263436.en.feature-description-include-personalized-no-cpn-medium.jpg) |
| HC-SR04 Ultrasound Sensor | Ultrasound Sensor | It detects the distance between itself and objects by emitting ultrasound signal. | Configured through code with respect to the datasheet. | Detecting the size and location of the parking space. We used ultrasound sensor because it detects objects within a range 2cm to 400cm with a ranging accuracy that can reach up to 3mm. | ![image](https://user-images.githubusercontent.com/73887463/204675659-51f4e52d-91a2-45e1-b799-8ae1507edde2.png)|
| Dagu Motor Controller, Car and Battery | Robotic car | It is a 4-wheel-drive chassis with independent suspension for each of its spiked wheels. Each wheel is connected to a DC motor for 4-wheel-drive operation. | Dagu controller will be connected to the microcontroller, which will send commands to it. | Dagu car will simulate our project’s functionality on a smaller-scale. | ![image](https://user-images.githubusercontent.com/73887463/204682207-5bb712c9-aaf2-4c7f-a7ab-d924d5c2e790.png) ![](https://www.robotpark.com/image/cache/data/PRO/91663/91663-Dagu-4WD-Thumper-Mobile-Platform-1-700x700.jpg) |
| Keyes HM10 Bluetooth Device | Bluetooth connector | It is designed for establishing short-range wireless data communication between two microcontrollers or systems. | Receive commands through UART | Connect to phone to get command “start”| ![](https://i.ebayimg.com/images/g/J30AAOSw9r1V-hI1/s-l500.jpg) |
| Connector wires | Generic | - | - | To connect the components | ![](https://5.imimg.com/data5/HX/XA/CB/SELLER-20589996/female-to-female-wire-connector-jumper--500x500.jpg) |
| USB A-to-C Cable | Generic | - | - | To connect the microcontoller to the PC | ![](https://www.marshallheadphones.com/dw/image/v2/BCQL_PRD/on/demandware.static/-/Sites-zs-master-catalog/default/dw3bb6ff8f/images/marshall/accessories/cables/large/pos-marshall-accessories-usb-cable.png) |

### Software Requirements
* **STMCubeMX**

Through a step-by-step procedure, STM32CubeMX is a graphical tool that facilitates easy configuration of STM32 microcontrollers and microprocessors along with the generation of the relating initialization C code for the Arm® Cortex®-M core ® Device Tree for the Arm® Cortex®-A core

* **Keil uVision IDE**

Project management, a run-time environment, build tools, source code editing, and code debugging are all combined in the Vision IDE into one efficient environment. uVision is simple to use and speeds up the design of embedded applications.


### Block Diagram
![image](https://user-images.githubusercontent.com/73887463/204681866-42afa49a-092b-4b11-84e9-3b3b4d3a7892.png)


## Progress I
### Pin Configurations
![image](https://user-images.githubusercontent.com/73887463/204691674-b0bc70cf-84ee-441a-86ef-3aafb25cbbd1.png)

### Implementation Details
* To send commands to the bluetooth connector, we use the ArduinoBlue mobile application.
* When the bluetooth connector receives the command, it propagates it to the microcontroller through UART1 (baud rate 9600). 
* When a command "S" is received, this means the car is in a parking garage, and thus should start looking for a parking spot. 
* When "S" is received, the Dagu car starts moving forward and the sensor starts to check whether there is a parked car/obstacle or if the depth of the parking spot is suitable for the car to park. 
* All commands send to the Dagu Motor controller are done through UART2 (baud rate 19200).
* For this milestone, we are using 1 ultrasound sensor that checks parking spots on the left side of the car. 
* To enable the ultrasound sensor, we send a 10us-pulse to the trig pulse.
* The sensor then emits ultrasound signal that hits obstacles and then senses the same signal as it returns to it again. The propagation delay between sending and receiving this signal is used to calculate the distance between the sensor and the obstacles. 
* When the sensor detects that there are no close obstacles, it starts keeping track of the time where the right side of the car remains obstacle-free. 
* We use this time and the known speed of the car to calculate the forward distance moved while the sensor had no obstacles in its path. 
* When the distance moved is enough for the width of the car, this means that the spot fits both the width and depth of the car, so the car stops. 
* The car then moves backwards until just before the parking spot and then moves to the left (90 degrees) to park perpendicular in the spot. 

***

### Schematic Diagram
![image](https://user-images.githubusercontent.com/73887463/204679491-1b942d76-dd65-4f0f-98a4-ba07128842e0.png)

***

### Physical Connections
![image](https://user-images.githubusercontent.com/73887463/204709370-b0cc748a-21da-42a2-a54a-30bb2e01f034.png)

***

### Demos
https://drive.google.com/drive/folders/1-DRMwbTN2zE0dIFT8QKYzydUQVYXPJFn?usp=sharing

***

## References
https://create.arduino.cc/projecthub/Techatronic/automatic-car-parking-system-project-using-arduino-ba2cb8