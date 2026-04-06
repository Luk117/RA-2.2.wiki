## HMI Design in CODESYS Visualization

<img width="822" height="489" alt="image" src="https://github.com/user-attachments/assets/14994993-7627-4edf-b31e-e910072eca5a" />

After completing the ladder logic, a Visualization was added to the project by right-clicking on Application → Add Object → Visualization

### Tank shape

<img width="408" height="596" alt="image" src="https://github.com/user-attachments/assets/922e9d79-456b-467d-9705-113cf038a6e3" />

A rectangle was drawn in the center of the canvas to represent the tank. The fill color was set to dark blue as the normal state. The Alarm state under Color variables was linked to PLC_PRG.H3, so the tank border turns red when the overflow condition is detected. The Use gradient color checkbox was unchecked to keep a solid color.


### Signal lights (H1–H5)

<img width="484" height="242" alt="image" src="https://github.com/user-attachments/assets/1737316d-ac6c-4ddc-888b-1996675472e7" />

Five ellipses were added to the right of the tank, one for each output. Each ellipse was configured as follows:

Color variables → Toggle color was linked to its respective variable (PLC_PRG.H1 through PLC_PRG.H5)
Colors → Normal state → Fill color was set to dark gray (light off)
Colors → Alarm state → Fill color was set to the corresponding color:

<img width="724" height="240" alt="image" src="https://github.com/user-attachments/assets/6726ef2d-9bde-493d-bef1-36bd6b7e04a4" />

<img width="1800" height="682" alt="image" src="https://github.com/user-attachments/assets/8aac69fd-80a3-4552-bb73-0f0e4604756c" />


### Input buttons (B1, B2, B3)

<img width="359" height="204" alt="image" src="https://github.com/user-attachments/assets/63224d67-1809-497f-8093-bce70d7d99d0" />

This part required some troubleshooting. The first approach was using Push Switch and Dip Switch elements from the toolbox. However, these elements only have an OnValueChanged event in their Input Configuration, which means they react when a value changes but do not actually write to the variable themselves. Because of this, clicking them had no effect on B1, B2, or B3.
The solution was to use plain Rectangle shapes as buttons instead. Rectangles have an OnMouseClick event available in their Input Configuration, which allows directly toggling a variable every time the shape is clicked. For each rectangle:

Right-click → Properties → Input configuration → OnMouseClick → Configure
Select Toggle Variable
Press ">" to move it to the active actions list
Type the variable name (PLC_PRG.B1, PLC_PRG.B2, or PLC_PRG.B3)
Click OK

The original Dip Switch elements were kept on screen as visual indicators to show the current state of each sensor, but the actual interaction is handled by the black rectangles below them.

Simulation and Testing

To run the simulation, Online → Simulation was enabled first from the menu. Then Online → Login (Alt+F8) was used to connect, followed by Debug → Start (F5) to run the program.
The following combinations were tested to validate the logic:

<img width="776" height="375" alt="image" src="https://github.com/user-attachments/assets/0a83eb87-4b7c-4bc3-9f2b-95c28fec54a9" />


Example:

<img width="897" height="479" alt="image" src="https://github.com/user-attachments/assets/b0b35b8e-5ee1-4d2e-b78b-9523a1f02ed1" />

<img width="837" height="495" alt="image" src="https://github.com/user-attachments/assets/f4d86df0-bcfd-4cc6-bd15-de812d25365f" />

<img width="863" height="517" alt="image" src="https://github.com/user-attachments/assets/6dbecc76-69ae-4407-88eb-d3f87ae7fc3e" />

<img width="945" height="529" alt="image" src="https://github.com/user-attachments/assets/f878f8fd-1a17-47d9-89c1-aed81131bee1" />




