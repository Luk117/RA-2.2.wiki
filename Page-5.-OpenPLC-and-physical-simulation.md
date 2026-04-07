## OpenPLC Implementation


<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/ca1e03dd-86aa-4bdf-b80e-bb6bb8e0f476" />


The second phase of the project involved recreating the tank level monitoring logic in OpenPLC Editor and deploying it to a physical Arduino Uno board.
Program Recreation in OpenPLC Editor
Since CODESYS does not offer a direct export option compatible with OpenPLC, the ladder logic program had to be recreated manually in OpenPLC Editor. The process was straightforward given that the logic had already been designed and validated in CODESYS. A new project called "TankLevel" was created, and all eight variables were declared in the variable table with their corresponding physical address mappings:

B1, B2, and B3 were declared as digital inputs using addresses %IX0.0, %IX0.1, and %IX0.2
H1 through H5 were declared as digital outputs using addresses %QX0.0 through %QX0.4

The same five ladder logic rungs were then built in OpenPLC's LD editor, replicating the exact logic from CODESYS including the four parallel branches in Rung 5 for the sensor error detection.
Pin Mapping and Board Configuration
In the Device Configuration screen, the Arduino Uno was selected as the target board. The Pin Mapping table was filled out to link each logical variable address to a physical Arduino pin:

Digital inputs B1, B2, B3 mapped to pins 2, 3, and 4
Digital outputs H1 through H5 mapped to pins 8, 9, 10, 11, and 12

Modbus RTU was enabled in the Communications settings with a baud rate of 115200 and Slave ID set to 0, which is required for the Arduino Uno to communicate with OpenPLC Runtime.

## Physical Hardware Implementation

<img width="1092" height="819" alt="image" src="https://github.com/user-attachments/assets/8d6fc9ee-4ca9-446f-b763-207f4ed8d382" />

<img width="837" height="612" alt="image" src="https://github.com/user-attachments/assets/ea640f92-529f-4fa6-84d6-ee4d21345c5d" />


### Components Used
The physical implementation used the following components:

* Arduino Uno microcontroller board
* 3 slide switches (simulating sensors B1, B2, B3)
* 5 LEDs: green (H1), yellow (H2), red (H3), white (H4), blue (H5)
* 5 resistors of 220Ω (one per LED)
* Breadboard
* Jumper wires (male-to-male and male-to-female)

### Circuit Assembly
The slide switches were used to simulate the three level sensors since the water sensors purchased give an analog output signal (0–1023) rather than a digital one, which is not directly compatible with OpenPLC's digital input addressing. The slide switches provide a clean digital HIGH or LOW signal depending on their position, making them ideal for this demonstration.
Each switch was connected with its center pin going to the corresponding Arduino input pin, one outer pin connected to GND, and the other outer pin connected to 5V. Sliding the switch toward the 5V side produces a HIGH signal (sensor active), and sliding toward GND produces a LOW signal (sensor inactive).

Each LED was connected through a 220Ω current-limiting resistor between the Arduino output pin and the LED's anode (long leg), with the cathode (short leg) connected to GND.

### Assembly Difficulties

Several challenges were encountered during the physical assembly:

The slide switches provided had three legs Identifying which was for what was an issue because there were no markings on the component, had to search on videos.
Additionally, a connection error related to Modbus RTU prevented the Arduino from being recognized by OpenPLC Editor after the initial upload. The error message read "Could not verify MD5 with target: Failed to get MD5 hash after retries." This was resolved by correcting the Serial1 to Serial issue described in the compilation section above, and recompiling the project.

Results
After resolving the compilation and connection issues, the physical system worked correctly. Moving the slide switches produced the expected LED responses in real time:

No switches active → H4 white LED (tank empty)
Only B1 active → H2 yellow LED (fill level too low)
B1 and B2 active → H1 green LED (fill level correct)
All three switches active → H3 red LED (fill level too high)
Any impossible combination (e.g. B2 active without B1) → H5 blue LED (sensor error)

The physical behavior matched the simulation results from CODESYS exactly, confirming that the ladder logic design was correct and that the OpenPLC implementation was a faithful reproduction of the original program.