## Requirements
* Windows 10/11
* Python 3.8.1
* Packages: PySide6, Numpy, OpenCV, PyAudio, PyQtGraph, Tkinter
* Delsys Trigno Discover Software
* Delsys Trigno SDK and XSensor Force Insole SDK

## Downloading Requirements
### Python Version
Please click the following link to download [Python 3.8.1](https://www.python.org/downloads/release/python-381/). This should automatically download pip, and you should be able to run the commands to download packages. If pip is not automatically installed, please follow this link to download [pip](https://pip.pypa.io/en/stable/cli/pip_download/). 

### Python Packages
The previously mentioned python packages can be installed via pip through the requirements.txt document. You will need to download the requirements.txt file, navigate to the folder through the command line, and run the following command to install all packages.

#### Navigation in Command Prompt 
```
cd "Path of Folder"
```

#### Downloading Requirements
```
pip install -r requirements.txt
```

## Delsys Trigno Discover
Delsys Trigno Discover is the default Delsys controller for their EMG hardware. It is also the only software where you can manually flash the Trigno Base station's memory. The software is available at the following [link](https://delsys.com/trigno-discover/).

## Delsys and XSensor SDK
You will also need licenses for the Delsy and XSensor SDKs for collecting data from either device. Please follow the appropriate instructions on their website to purchase and download the SDKs. Additionally, the Delsys SDK has certain setup instructions for its software to function. Please follow the link to correct configure the [Delsys SDK](https://github.com/delsys-inc/Example-Applications/tree/main/Python). 