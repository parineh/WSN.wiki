# Wireless Communication System

This segment delves into the rationale behind employing a wireless communication system.

## 1 Background and Motivation for Wireless System

Presently, all conventional traffic signal controllers, both fixed-timed and adaptive, rely on cable connections to interact with the installed equipment at intersections. However, these conventional methods face significant issues:

- Feasibility: In some scenarios, using cables to interconnect equipment at an intersection is not feasible, such as controlling traffic lights on one side of an overpass while the traffic controller is on the opposite side.- Cost and Time: Cable connections are both costly and time-consuming, during installation and maintenance.
- Vulnerability: Cables are vulnerable to environmental factors that can cause disconnections.
- Interference: Cables can transfer unwanted materials such as reactive power or various types of noise.

Given these challenges, there is a strong motivation to develop a new method for interconnecting traffic control equipment:

- Cost and Speed: A system that is cheaper and faster to install and maintain.
- Security: Ensuring the system is secure and safe against intrusions.
- Comprehensive Coverage: The wireless network must account for all possible scenarios, including the introduction of necessary equipment, continuous monitoring of equipment presence, and how the system reacts if any equipment is removed from or joined to the network.
- Expandability: The system should be easily expandable.
- Ease of Implementation: Settings must be straightforward to implement.

The project aims to achieve these motivations, with specific goals including:

- SCATS Compatibility: Establishing connections between SCATS-compatible intelligent traffic controllers and traffic signal heads.
- SCATS-Inspired Configuration: Implementing a network configuration inspired by SCATS parameters and compatible with it.

Assessments conducted reveal that up to 70% of malfunctions in intelligent traffic controllers under the SCATS system are attributable to LCB boards, with a substantial portion of these issues stemming from cable-related connections or the transmission of reactive power from faulty traffic signals. Consequently, implementing a wireless system that facilitates isolation between the controller and the lights can significantly reduce the likelihood of such challenges arising.

## 2 General Operation Overview of Wireless Communication System

To meet traffic requirements while ensuring security, ease of setup, and usage, the wireless communication system features specific attributes.

### In the Transmitter Section:
- Facilitates easy installation of the transmitter, located at the traffic controller.
- Supports sampling of a minimum of one to a maximum of sixteen signal groups, compatible with standard traffic controllers under SCATS, including Tyco, ATC, and QTC.
- Configures Site-ID to prevent interference with neighboring sites.
- Performs power scanning on available channels to select the optimal ones.
- Protects sensitive device settings with a password.
- Determines the number of receivers connected to the transmitter before or during operation.
- Configures the number of active sampling inputs before or during operation.
- Conducts real-time polling of the receiver modules to ascertain their communication status (disconnected or connected), displayed on an LCD screen.
- Displays module operating voltage, temperature, and received signal strength.
- Logs communication errors within the system.
- Detects potential operational issues at the intersection and issues flashing commands to all receivers for fault rectification.
- Uses three LEDs to display the transmitter module operation and network status.

### In the Receiver Section:
- Facilitates straightforward installation of receivers at traffic light locations.
- Configure Site-ID to prevent interference with adjacent sites.
- Supports the connection of up to sixteen receivers to a single transmitter.
- Allows assignment of module names for data transmission to the transmitter.
- Provides up to six signal groups per receiver.
- Includes provision for duplicate signal groups.
- Enables assignment of signal group numbers for each output.
- Allows individual color assignments for each output in flasher mode (yellow or red flashing).
- Displays receiver module operation status via three LEDs.

## Wireless Communication System Structure

In this section, the structure of the wireless communication system is elucidated. This system consists of two main components: the transmitter and the receiver. The transmitter samples outputs from the traffic controller and transmits the information to the receiver. The term "outputs from traffic controllers" refers to the voltage that controls the on/off status of traffic lights. This voltage, which may vary between 110 and 220 volts depending on different countries, is converted into other voltage levels. After necessary calculations and encoding, it is wirelessly transmitted. The receiver receives and retrieves the wireless information, then, based on the settings on the board, selects the desired signal groups and turns them on or off on its outputs.

![image](https://github.com/parineh/WSN/assets/88362316/ccb56925-9233-4338-a8b7-eb2b99026a3b)


### General Transmitter Design

The transmitter section itself comprises two main parts: the sampling circuit and the control, logic, and wireless circuit. The communication between these two sections is as follows:

![01](https://github.com/parineh/WSN/assets/88362316/11bcfd9f-59e4-48ad-a4ee-edf0964b725d)

According to the diagram, the transmitter section can perform sampling from all outputs of the traffic controller, but it is not mandatory to connect to all outputs. In other words, the transmitter system can be configured to operate with a minimum of one sampling board (four signal groups) up to a maximum of four sampling boards (sixteen signal groups). The number of sampling boards is recorded in the device menu. The sampling boards convert the status information of each signal group into voltage levels understandable by the transmitter board and transmit them to the transmitter board.


### General Receiver Design

In the receiver section, wireless data is received, decrypted, and analyzed. Based on the settings configured on the receiver board, a minimum of one or a maximum of six signal groups are selected. The relevant information is then transmitted to the output boards. The output boards serve as voltage-level converters capable of turning traffic lights on or off. This operation is performed according to the diagram below.

![image](https://github.com/parineh/WSN/assets/88362316/3855497b-b8c6-421f-9cbb-6ad255c7eba5)

The company asked us to design based on their readily available output cards:

![image](https://github.com/parineh/WSN/assets/88362316/5ed2f843-d2fc-45cd-a0e4-97c2d89a5fb9)

So the connection in the receiver side would be like:

![image](https://github.com/parineh/WSN/assets/88362316/142c34f1-504a-46af-aae6-9a809b5ab7a6)
![image](https://github.com/parineh/WSN/assets/88362316/578cd59f-00c3-4a2d-8705-afd1a9502a86)




## Hardware Design
n this section, we examine the hardware architecture and features of the system. Given the system's structure, this section comprises five components,:

- Sampling Board
- Main Board
- Radio Board
- Receiver Board
- Output Card


### Structure of the Sampling Board

Typically, the maximum number of definable signal groups in standard traffic controllers is 16. Considering that each signal group may include two or three outputs (for pedestrians or vehicles), for sampling from 16 signal groups, we require 48 inputs. To prevent the electronic board from becoming overly large and to simplify repairs and maintenance, these 48 inputs are divided into four boards. Additionally, with this modular design, for each active LCB (Output Controller Board in SCATS-based intelligent controllers), we need one sampling board. The method of connecting signal groups to the sampling board will be discussed in subsequent sections.

![image](https://github.com/parineh/WSN/assets/88362316/718c5ea1-2695-4ab5-8be9-1969d9c190af)
 
To maintain proper isolation between the pins sampling 220 volts, the pins on the Phoenix connector are spaced apart. Therefore, when connecting cables to the connector, this point should be considered to ensure safety.

### Structure of the Main Board
The transmitter board bears multiple responsibilities and plays a pivotal role in the system. Some of the tasks assigned to this board include:

- Reading status information of group signals from the sampling boards.
- Configuration settings related to the wireless module:
  - Operating mode of the module
  - Site-ID
  - Coding and decoding of information
- Establishing communication with receiver modules:
  - Transmitting information related to group signals to the receivers
  - Polling each module to determine its operational status
  - Sending flashing commands to the intersection if at least one receiver's absence is confirmed
- User interface for system settings:
  - Adjusting the number of receiver modules
  - Monitoring the presence or absence of modules
  - Viewing communication error logs
  - Determining the number of inputs by configuring active LCBs in the inputs
  - Password modification
  - Viewing module status:
    - Input voltage
    - Module temperature
    - Received signal strength from the last exchanged frame
- LEDs displaying system operation status.

![image](https://github.com/parineh/WSN/assets/88362316/94be38e0-ed32-4dc3-b554-0daa4218d91c)

Each of the sampling boards is connected from one side to terminals on the intelligent controller cabinet and from the other side to IDC connectors located on top of the transmitter board. The sampling boards connected to LCBs one to four are sequentially linked to the transmitter board from left to right.

![image](https://github.com/parineh/WSN/assets/88362316/975e6a2a-510e-41d9-aaaa-3ed5aef37118)

Settings Menu:
![image](https://github.com/parineh/WSN/assets/88362316/c4daf7c1-b9df-42d7-bca0-ccebb89729e0)

Site-ID Menu:
![image](https://github.com/parineh/WSN/assets/88362316/0969733d-4afc-4702-930f-5095cbab7b58)

Connection to Receivers Status LEDs:
![image](https://github.com/parineh/WSN/assets/88362316/30360b31-afec-47f0-9ebf-d9152b0f5c79)
![image](https://github.com/parineh/WSN/assets/88362316/d98ed9c2-2730-44cd-ab74-9e2a770c43d7)

Voltage Indicator LEDs:

![image](https://github.com/parineh/WSN/assets/88362316/f3e61bf6-8a8b-4508-92c6-682a484134f6)


Radio Board:

![image](https://github.com/parineh/WSN/assets/88362316/ed4a5fe8-9ad6-4963-bc14-b87ca1ef64a3)


### Receiver Board:
The receiver board has multiple capabilities within the system. Some of the functionalities of this board include:

- Wirelessly receiving and decrypting data from the transmitter.
- Configuring settings related to the wireless module:
  - Module operating mode
  - Site-ID
  - Coding and decoding of data
  - Receiving commands sent by the transmitter for operation in different modes:
      - Normal mode: Receiving group signal data and displaying it on outputs.
      - Flasher mode: Flashing outputs to maintain communication with the transmitter.
  - Selecting the flashing color to determine priority in sensitive pathways.
  - Detecting connection or disconnection from the transmitter and adjusting the flashing or normal operation accordingly.
  - Selecting the group signals to display on outputs using embedded jumpers for each output.
  - Determining the module code (a code used during the introduction of each receiver to the transmitter; also utilized by the transmitter to display connection status of receivers on LCD).
  - LEDs for momentary system operation display.
  - Displaying received signal strength through three LEDs.

![image](https://github.com/parineh/WSN/assets/88362316/7a439d11-6cec-4aa5-bb2b-89420f841374)

![image](https://github.com/parineh/WSN/assets/88362316/5eb3e468-0228-476b-a2af-61f56ce41f85)

Each receiver module can control up to six group signals. To maintain consistency with the previous products of the Intelligent Transportation Systems company, output cards from this company, each capable of controlling five outputs, are utilized. Therefore, with four cards, we have twenty outputs at our disposal, which is sufficient since we are controlling six group signals (eighteen signals).


Assigning the signal groups to the outputs:

![image](https://github.com/parineh/WSN/assets/88362316/0e7b037b-0a93-445b-8310-3d26993adeff)
![image](https://github.com/parineh/WSN/assets/88362316/17d76806-c445-42c5-bb9d-50d38c2f0351)

Define the receiver module code:

![image](https://github.com/parineh/WSN/assets/88362316/b81c6ddb-3932-4711-a39c-611a60f5d067)
![image](https://github.com/parineh/WSN/assets/88362316/7fcf1d6d-f384-4ee3-99f1-b43dd612c741)

Defining the color of the flasher mode (Yellow or Red):

![image](https://github.com/parineh/WSN/assets/88362316/4b99c919-271f-4861-b3ac-15218999dbbd)
![image](https://github.com/parineh/WSN/assets/88362316/e732a870-ea9a-4660-bb7e-d23aacc328d5)


Defining Site-ID:

![image](https://github.com/parineh/WSN/assets/88362316/404de2a7-5bb3-42e2-91ef-954315296891)


Expandable pedestrian push button trigger:
![image](https://github.com/parineh/WSN/assets/88362316/3ec552fc-c3fa-4091-ab67-191e3540231f)



## Menu options

![image](https://github.com/parineh/WSN/assets/88362316/6b25a7d4-3861-49f2-8d48-dea04e3f7e10)

![image](https://github.com/parineh/WSN/assets/88362316/81ab5e77-fd0b-455e-9f4b-43883343df97)

![image](https://github.com/parineh/WSN/assets/88362316/44e13223-292f-42ee-bfdb-486effcd9491)

![image](https://github.com/parineh/WSN/assets/88362316/9e1f2290-599d-4f45-9a10-8dd29c9def13)

![image](https://github.com/parineh/WSN/assets/88362316/a43083db-1862-44bb-842b-72fb0b3b636e)

![image](https://github.com/parineh/WSN/assets/88362316/023021aa-4c5a-43d7-876e-b5213cd241bc)
![image](https://github.com/parineh/WSN/assets/88362316/00e3b8e1-2b6d-4b7c-9ddf-6be944fe4e32)
![image](https://github.com/parineh/WSN/assets/88362316/e67b7625-507d-46fb-ae29-1182a10eeea5)

![image](https://github.com/parineh/WSN/assets/88362316/36fbc434-14f6-45bb-b7be-6e1db5f708e6)
![image](https://github.com/parineh/WSN/assets/88362316/6532661d-d02b-401c-b866-19f3e1f558f7)

