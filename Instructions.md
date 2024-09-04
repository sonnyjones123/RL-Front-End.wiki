## Instructions

### Flashing Trigno Base Station Memory
Please open the "Trigno Discover" software. There should be a gear icon in the bottom-right corner of the software. Click on the gear icon and select "reset base flash memory."

### Initiating GUI
The Main GUI can be opened by running the RL Front End.py file. 

### Selecting Components
![image](https://github.com/user-attachments/assets/c463e74f-ed35-4592-8b3c-bb12b1b5505e)

When entering the GUI, you will see a components widget in the top left corner with checkboxes of all available components. When you select a component, it will enable the button to start the configuration sequence for the selected component. Select components will have sub-selections. These are related to component behavior and can be initialized depending on user intent.

### Delsys Setup
![image](https://github.com/user-attachments/assets/cb2649bb-7d22-4009-a6dc-821d142f992e)

1. Connecting To Delsys:
* To connect to the Delsys, make sure that the Delsys Trigno Base is connected to the workstation and is powered up. Press the connect button to start the connection sequence. 
2. Connecting or Scanning for Sensors
* If you are initiating the system from startup, enter the number of sensors you would like to connect in the "Enter Num Sensors" text edit box and then click Pair Sensors. You will be prompted to tap each Delsys Sensor on the magnetic connection spot on the Base box. You will know when the sensor is successfully connected when you get a popup box that asks where the sensor will be placed.
* If your program crashes and you are initiating the system after a previous failure, you can click scan sensors. This will search for the sensors that you connected previously and will reinitiate them in the program. You will be prompted for each sensor connected to the input, where the sensor will be placed with a popup box.
* NOTE: If Default Delsys Configuration is selected, it will automatically populate sensor placement. You will not need to manually enter sensor configurations.
3. Selecting Sensors
* If you want to select all sensors connected, you can press the Select All Sensors Button. Just to let you know, if you are trying to set the sample mode of all sensors to be the same, you will want to follow the previous instructions.
* If you want to select individual sensors for sample mode setup, you will want to click the button with the appropriate sensor number. You will notice that the Sensors Selected list will propagate with the number of the sensors you clicked. After all the sensors you would like to select and propagate in that list, hit the Select Sensor(s) button.
4. Setting Sample Modes
* After selecting the sensors you want, select the sample mode with the Sensor Mode Dropdown and set the mode by clicking either the Set Sample Mode or Set All Sample Mode Button. The Set All Sample Mode Button will set all the sensors connected to a certain sample mode. Just to let you know, this will not work if you have different sensors connected. The Set Sample Mode Button will set all previously selected sensors to the sample mode in the drop-down.
5. Configuring
* After the previous steps. you can click the config button, and it will configure that data saving file to accept Delsys data. An EMG plot will also be added to the GUI to display incoming EMG signals. You can change the sensor being viewed through the dropdown under the display.
* If Delsys MVC is selected in the component tracker, the MVC protocol will automatically begin. Please follow the instructions listed on ASOP-003 if the default Delsys configuration is selected.
  
### XSensor Setup
![image](https://github.com/user-attachments/assets/1bb4986e-c0e1-4b69-9d12-c0fc1272fb96)

1. Entering Participant Weight
* This entry box will assume a numerical entry. Please put the approximate weight in pounds.
2. Configuring XSensor Insoles
* To configure the XSensor Insoles, you will click the "Configure" button. The program will freeze during this process but will be complete in 30-60 seconds. I just wanted to let you know that this operation was successful when the connect button was enabled. 
3. Connecting XSensor Insoles
* To connect to the XSensor Insoles, click the connect button. This will also freeze the program for 10-30 seconds but will finish and add a plot to the GUI showing the XSensor sensors. 

### RL Configuration
![image](https://github.com/user-attachments/assets/656a88df-e9b9-48f2-9c37-e5302f3f7b53)

1. Current Limitations
* Currently, this section is only used to mark transitions between one terrain and another. If you wish to do so, please continue this section.
2. Setting Up
* Currently, the only instruction is to hit the configure button in this widget.
3. Marking Terrain Transitions
* Terrain transitions can be marked using the buttons under "Terrain Transitions". You will want to select the starting terrain before the start of the trial. When a person moves onto a different terrain, you will click the button associated with the transitioned terrain. We are quantifying terrain transition as the first step a person takes on a new terrain. These will be marked in the associated h5py file with the trial.

### Note Taker
![image](https://github.com/user-attachments/assets/335aafc1-86f3-42d8-8620-df7994a2cbd8)

1. Configuring Note Taker
* The note taker will be configured and activated once the Data File Configuration protocol has concluded. You can add a note by typing in the given text box and pressing the "Add Note" button.

### Data File Configuration
![image](https://github.com/sonnyjones123/RL-Front-End/assets/68479357/3a5d6eef-1162-47b8-a289-c27ba783cfb6)

1. Configuring Experiment Name
* To configure the Experiment Name, edit the default text in the "Enter Experiment Name" box with the name of your current experiment. 
2. Selecting Trial Number
* From the trial number drop-down box, please select the current trial number.
3. Configuring File
* Click the "Config File" button to configure the save file with the experiment name, trial number, and a save file with the h5py format for data saving. This will also enable the Note-Taking application's Start Data Collection and Add Note buttons. You can now start the trial and add notes to your trial if needed.

### Data Collection
1. Start and Stop Data Collection
* To start data collection, please hit the "Start" Button. This will start collection from all components selected and save data incrementally to the configured data files. When you want to stop your trial, please click the "Stop" Button.
* NOTE: It will take a second for the data collection to begin, mostly due to the long XSensor start time. When there is data populating on the EMG graph, you can notify the participant to start.
2. Closing File
* To correctly close the save file, you will need to click the "Close File" Button after a trial. 
3. Completing Another Trial
* If you want to record another trial, please select the next trial from the DropDown menu. Then hit "Config File." You can then go ahead and follow the instructions above to complete another trial. 
