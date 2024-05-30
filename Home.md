# Wireless Communication System

This segment delves into the rationale behind employing a wireless communication system.

## 1 Challenges Associated with Cable Deployment

Presently, all conventional traffic signal controllers both fixed-timed and intelligent, rely on cable connections to interact with the installed equipment at an intersection. In response to observed installation and operational challenges encountered with traffic control systems, particularly in roadway settings, the proposition of a wireless communication system between the equipment stationed at intersections emerges. These challenges encompass difficulties or impossibilities associated with conventional cable routing in select roadways, such as controlling the traffic lights or other equipment on one side of an overpass while the traffic controller resides on the opposite side, as well as recurrent cable disconnection due to various factors. This includes high costs associated with installation and maintenance, along with protracted implementation timelines. Assessments conducted reveal that up to 70% of malfunctions in the intelligent traffic controllers under the SCATS system are attributable to LCB boards, with a substantial portion of these issues stemming from cable-related connections or the transmission of reactive power from faulty traffic signals. Consequently, the implementation of a wireless system, facilitating isolation between the controller and the lights, mitigates the likelihood of such challenges arising.

In addition to addressing previous challenges, the wireless communication system offers straightforward implementation and usage, coupled with remarkable flexibility. By considering specific features, transmitter and receiver modules can be easily configured and deployed to be used at any intersection. Furthermore, the system boasts comprehensive security, ensuring resistance to unauthorized access.

## 2 General Operation Overview of the Wireless Communication System

To meet traffic requirements while ensuring security, ease of setup, and usage, the wireless communication system features specific attributes.

### In the Transmitter Section:
- Easy installation of the transmitter, located at the traffic controller.
- Sampling of a minimum of one to a maximum of sixteen group signals (compatible with standard traffic controllers under SCATS such as Tyco, ATC, and QTC).
- Configuration of Site-ID to prevent interference with neighboring sites.
- Channel scanning for available frequency channels to utilize the best ones.
- Protection of sensitive device settings with a password.
- Determination of the number of receivers in the transmitter before or during operation.
- Configuration of the number of active sampling inputs before or during operation.
- Real-time counting of receivers and determination of their communication status (disconnected or connected), displayed on an LCD screen.
- Display of module operating voltage, temperature, and received signal strength.
- Logging of communication errors within the system.
- Ability to change passwords.
- Detection of potential operational issues at the intersection and issuance of flashing commands to all receivers for fault rectification.
- LED status display for transmitter module operation and network status using three LEDs.

### In the Receiver Section:
- Easy installation of receivers, situated at the traffic lights.
- Configuration of Site-ID to prevent interference with neighboring sites.
- Connection of sixteen receivers to the transmitter.
- Assignment of module names for identification to the transmitter.
- Provision of up to six group signals per receiver.
- Capable of displaying duplicate group signals.
- Assignment of group signal numbers for each output.
- Individual color assignment for each output in flasher mode (yellow or red flashing).
- Display of receiver module operation status using three LEDs.


## Wireless Communication System Structure

In this section, the structure of the wireless communication system is elucidated. This system consists of two main components: the transmitter and the receiver. The transmitter samples outputs from the traffic controller and transmits the information to the receiver. The term "outputs from traffic controllers" refers to the voltage that controls the on/off status of traffic lights. This voltage, which may vary between 110 and 220 volts depending on different countries, is converted into other voltage levels. After necessary calculations and encoding, it is wirelessly transmitted. The receiver receives and retrieves the wireless information, then, based on the settings on the board, selects the desired group signals and turns them on or off on its outputs.

![image](https://github.com/parineh/WSN/assets/88362316/ccb56925-9233-4338-a8b7-eb2b99026a3b)

## General Transmitter Design

The transmitter section itself comprises two main parts: the sampling circuit and the control, logic, and wireless circuit. The communication between these two sections is as follows:

![01](https://github.com/parineh/WSN/assets/88362316/11bcfd9f-59e4-48ad-a4ee-edf0964b725d)

According to the diagram, the transmitter section can perform sampling from all outputs of the traffic controller, but it is not mandatory to connect to all outputs. In other words, the transmitter system can be configured to operate with a minimum of one sampling board (four signal groups) up to a maximum of four sampling boards (sixteen signal groups). The number of sampling boards is recorded in the device menu. The sampling boards convert the status information of each signal group into voltage levels understandable by the transmitter board and transmit them to the transmitter board.



