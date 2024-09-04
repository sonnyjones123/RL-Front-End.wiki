## Device Configuration
### Delsys
When opening the DelsysEMG.py file in RLDependencies, there are two class variables called self.key and self.license. Additionally in AeroPy/TrignoBase.py there is an additional key and license variable. You will need to replace those with your key and license, obtained from purchasing access with Delsys, to access the Delsys Trigno Base System through the API. 

There is a class variable named self.sampleModeList that contains a list of different settings that each sensor can be set to. This will be displayed in the GUI in a dropdown when you are setting sample modes. You will need to replace these with the appropriate samples modes that you desire. The most up to date sample modes can be found by running a Jupyter Notebook, connecting a sensor, and looking at the sensors available sample modes. Instructions for doing this are below.

#### Creating DelsysEMG Instance
```Python
DelsysEMG = DelsysEMG()
```

#### Connecting to Delsys Trigno Base
```Python
DelsysEMG.connect()
```

#### Connecting Sensor
This will connect one sensor. You can replace the number with however many sensors you would like to connect. For this instance, we will be connecting the one sensor to find its available sample modes. 
```Python
DelsysEMG.connectSensors(1)
```

#### Selecting Sensor
Note: The sensors paired are numbered at index 0 and increase in index based on the pairing sequence.
```Python
DelsysEMG.selectSensor(0)
```

#### Printing Available Sample Modes
```Python
DelsysEMG.availableSensorModes(0)
```

The GUI is current set up with Delsys Sensor numbers from the NERVES Lab System. You will need to edit the SensorList class variable in the DelsysEMG.py file. For proper functioning of the program, you will need to replace the list with the list of sensors that you have. The SensorList variable should contain the sensor ID listed on the package the individual sensor was shipped in, in the position appropriate to what number you are assigning the sensor based on its position in the Trigno Base. For instance, if you have sensor with ID 75503 and are labeling it sensor 1, it should be in the first position in the list. If your sensor doesnt have the sensor ID listed on the package, you can simply connect the sensor to the base following the same commands as finding the available sensor sample modes, and the connectSensor() function should output the sensor name. 

### XSensor
When connecting XSensor for the first time, you will need to manually connect them via bluetooth. Sometimes the sensors will not show up in bluetooth. If that is the case, open your bluetooth settings and set Bluetooth Devices Discovery to advanced. Then you should be able to see the XSensors. They should be labeled with WSPK[ModelNumber]-[UnitNumber] ie. WSPK4-00369. Click to connect. They should quickly connect and disconnect. 