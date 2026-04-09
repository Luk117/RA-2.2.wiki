
<img width="750" height="400" alt="image" src="https://github.com/user-attachments/assets/278a122b-68f7-4d4e-adee-f1f16e55d6c5" />


***




As a student learning about industrial automation, I have found that HMI (Human Machine Interface) is essentially the graphical window that allows an operator to interact with a machine, system, or device (Industrial Automation, n.d.). It simplifies complex industrial processes by providing real-time control and monitoring through tools like touch screens, buttons, and switches (Industrial Automation, n.d.).
How HMI Works

The core logic of an HMI involves connecting graphical symbols to the underlying control program.

**Integrated Environment:** In CODESYS, the HMI is integrated directly into the development system, which is a huge advantage because you can develop your control code and your user interface in the same software (Bourke, 2025). This means you don't have to spend time exporting and importing tag lists, as the HMI has easy access to all variables in the application (Bourke, 2025).

**Variable Linking:** You create variables in your program—either locally within a specific section or globally in a Global Variable List (GVL)—and then link them to graphical objects (Nagda, 2024). For example, a "lamp" object on the screen can be linked to a boolean variable so that it changes color when the PLC logic turns that variable on (Industrial Automation, n.d.; Nagda, 2024).

**Input Configuration:** You can make the HMI interactive by configuring Input Actions. For instance, a button can be set to Execute ST (Structured Text) code to increment a counter or use a toggle/tap action to change a variable's state (CODESYS GmbH, n.d.; Industrial Automation, n.d.).
Dynamic Properties: HMIs can also be programmed for dynamic changes, such as using Structured Text to change an object's color to red during a warning or green during normal operation using hexadecimal RGB values (Kanjariya, n.d.).

### **Working under CODESYS Simulation**

One of the most helpful features for students is the Local Display, which allows you to monitor and interact with a visualization directly in the development system while connected to a runtime instance (Bourke, 2025). This acts as a virtual test environment before you ever touch real hardware.

### To run a simulation, you generally follow these steps:

Write your PLC logic using a language like Ladder Diagram (LD) or Structured Text (ST) (Nagda, 2024).
Add a Visualization object to your project application (Industrial Automation, n.d.; Nagda, 2024).
Design the screen by dragging elements (like lamps, switches, or meters) from the Toolbox onto the canvas (Industrial Automation, n.d.; Nagda, 2024).
Link the element properties to your PLC variables (e.g., PLC_PRG.start_button) (Industrial Automation, n.d.).
Enable Simulation mode, "Login," and then "Start" the project to see the HMI respond to your logic in real-time (Industrial Automation, n.d.; Nagda, 2024).

This simulation setup is perfect for troubleshooting and verifying that your interface correctly displays system states like alarms or process values (Industrial Automation, n.d.; CODESYS GmbH, n.d.).


References (APA Style)
Bourke, K. (2025, August 5). Visualization Options for CODESYS. RealPars. https://realpars.com/codesys-visualization/
CODESYS GmbH. (n.d.). Configuring User Inputs for Visualization Elements. CODESYS Online Help.
Industrial Automation. (n.d.). How to Create a Visualization in Codesys | Switch, Button & Lamp | Tutorial #24 [Video]. YouTube. https://www.youtube.com/watch?v=YOUR_VIDEO_ID
Nagda, V. (2024, May 7). CODESYS HMI Interface. Inst Tools. https://instrumentationtools.com/codesys-hmi-interface/