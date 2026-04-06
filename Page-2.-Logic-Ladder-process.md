<img width="780" height="500" alt="image" src="https://github.com/user-attachments/assets/a775f407-e53e-4b0e-b2fa-7e1173fb67ea" />

## Understanding the Problem First

<img width="550" height="500" alt="image" src="https://github.com/user-attachments/assets/b406f35e-4363-4cc3-b31a-b178875b2a6b" />

The key insight is that sensors work like a <strong>liquid column</strong>: if B1=1 (above liquid), then B2 and B3 must also be 1. Any other combination is physically impossible → error

* B1 | BOOL | Input – Tank empty sensor
* B2 | BOOL | Input – Minimum fill sensor
* B3 | BOOL | Input – Overflow sensor
* H1 | BOOL | Output – Fill level correct
* H2 | BOOL | Output – Fill level too low
* H3 | BOOL | Output – Fill level too high
* H4 | BOOL | Output – Tank empty
* H5 | BOOL | Output – Sensor error

<img width="1207" height="230" alt="image" src="https://github.com/user-attachments/assets/bba51a4c-0ca6-48d9-8e48-3b07f431da99" />

All variables were declared inside the PLC_PRG program using a simple VAR block. It is important to use plain VAR instead of VAR_INPUT or VAR_OUTPUT, because apparently (at least in my case) using VAR_INPUT prevents the HMI and the watch window from writing values to the variables during simulation, which blocks testing.


## Ladder Logic Implementation

Once the variables were declared, the next step was building the ladder logic rungs in CODESYS. The program has 5 rungs in total, each one controlling a different output signal light.

Rung 1 – H1 (Fill level correct): This rung activates when B3 is OFF, B2 is ON, and B1 is ON. This means the water is above the minimum fill level but hasn't reached the overflow point yet, which is the normal operating condition.

<img width="773" height="139" alt="image" src="https://github.com/user-attachments/assets/e3c38ce5-a7a4-47fd-adec-4df0cfa62bc3" />


Rung 2 – H2 (Fill level too low): Activates when B3 is OFF, B2 is OFF, and B1 is ON. The water is above the tank empty sensor but hasn't reached the minimum fill level yet.

<img width="794" height="142" alt="image" src="https://github.com/user-attachments/assets/406274f9-1b56-4b37-9512-acd5b9f6f45b" />


Rung 3 – H3 (Fill level too high): Activates when all three sensors are ON (B3, B2, and B1). This means the water has reached the overflow sensor, which is dangerous.

<img width="798" height="139" alt="image" src="https://github.com/user-attachments/assets/e59945a1-519a-4c4a-8ad6-a34398371072" />


Rung 4 – H4 (Tank empty): Activates when all three sensors are OFF. The tank has no water at all. This is a valid state and is NOT considered an error.

<img width="800" height="146" alt="image" src="https://github.com/user-attachments/assets/f661a2fc-86b0-4faf-bf1d-f124c41710fd" />


Rung 5 – H5 (Sensor error): This is the most complex rung. It uses parallel branches to detect any physically impossible sensor combination. Since the sensors are stacked vertically in the tank, if a higher sensor is ON, all sensors below it must also be ON. Any combination that violates this rule triggers H5. The impossible combinations are:

B3 ON but B1 OFF
B3 ON but B2 OFF
B2 ON but B1 OFF
B3 OFF, B2 ON, B1 OFF

<img width="942" height="411" alt="image" src="https://github.com/user-attachments/assets/f5c0c882-5973-4c94-86fe-cfd83ca6770f" />


All four branches are connected in parallel (OR logic), so any single impossible combination is enough to trigger the error light.

