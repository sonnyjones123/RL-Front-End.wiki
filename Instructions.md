## Instructions
### Selecting Components
![image](https://github.com/sonnyjones123/RL-Front-End/assets/68479357/c36d2d06-bb69-4fe8-9da3-a454da358c8f)

When first entering the GUI, you will see in the top lefthand corner a components widget with checkboxes of all available components. When you select a component, it will enabled the button to start the configuration sequence for the selected component. 

### Delsys Setup
![image](https://github.com/sonnyjones123/RL-Front-End/assets/68479357/4aeab480-67fc-4ddd-8347-824b0698ae72)

1. Connecting To Delsys:
* To connect to the Delsys, make sure that the Delsys Trigno Base is connected to the workstation and is powered up. Press the connect button to start the connection sequence. 
2. Connecting or Scanning for Sensors
* If you are initiating the system from startup, enter in the number of sensors you would like to connect in the "Enter Num Sensors" text edit box and then click Pair Sensors. You will be prompted to tap each Delsys Sensor on the magnetic connection spot on the Base box. You will know when the sensor is successfully connected when you get a popup box that asks for where the sensor will be placed.
* If for instance your program crashes and you are initiating the system after a previous failure, you can click scan sensors. This will search for the sensors that you connected previously and will reinitiating them in the program. You will be prompted for each sensors connected to input where the sensor will be placed with a popup box.
3. Selecting Sensors
* If you want to select all sensors connected, you can simply press the Select All Sensors Button. Be aware that if you are trying to set the sample mode of all sensors to be the same, you will want to follow the previous instruction.
* If you are wanting to select individual sensors for sample mode setup, you will want to click the button with the appropriate sensor number. You will notice that the Sensors Selected list will propagate with the number of the sensor you clicked. After all the sensors you would like to select and propogated in that list, hit the Select Sensor(s) button.
4. Setting Sample Modes
* After selecting the sensors that you want, you can select the sample mode with the Sensor Mode Dropdown and set the mode by clicking either the Set Sample Mode or Set All Sample Mode Button. The Set All Sample Mode Button will set all the sensors connected to a certain sample mode. Be aware this will not work if you have different sensors connected. The Set Sample Mode Button will set all previously selected sensors to the sample mode in the drop down.
5. Configuring
* After the previous steps. you can click the config button and it will configure that data saving file to accept Delsys data. A EMG plot will also be added to the GUI to display incoming EMG signal. You can change the sensor being view through the dropdown under the display.  
