## HMI Design in CODESYS Visualization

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

<img width="1176" height="682" alt="image" src="https://github.com/user-attachments/assets/8aac69fd-80a3-4552-bb73-0f0e4604756c" />

