## Device Configuration
### Delsys
When opening the DelsysEMG.py file, there are two class variables called self.key and self.license. You will need to replace those with your key and license to access the Delsys Trigno Base System through the API. Additionally, there is a class variable named self.sampleModeList that contains a list of different settings that each sensor can be set to. This will be displayed in the GUI in a dropdown when you are setting sample modes. You will need to replace these with the appropriate samples modes that you desire. The most up to date sample modes can be found by running a Jupyter Notebook, connecting a sensor, and looking at the sensors available sample modes.

#### Creating DelsysEMG Instance
```
DelsysEMG = DelsysEMG()
```

#### Connecting to Delsys Trigno Base
```
DelsysEMG.connect()
```

#### Connecting Sensor
This will connect one sensor. You can replace the number with however many sensors you would like to connect. For this instance, we will be connecting the one sensor to find its available sample modes. 
```
DelsysEMG.connectSensors(1)
```

#### Selecting Sensor
Note: The sensors paired are numbered at index 0 and increase in index based on the pairing sequence.
```
DelsysEMG.selectSensor(0)
```

#### Printing Available Sample Modes
```
DelsysEMG.availableSensorModes(0)
```

