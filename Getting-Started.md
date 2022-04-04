# Installation

## Prerequisites

There are several python packages are required to run the AstroScheduller are listed below. All those packages are included in a standard Anaconda environment. 
 
 - numpy
 - matplotlib
 - requests

The `Astropy` Package is not required by the AstroScheduller. However, it is highly recommended to have once, since several AstroScheduller functions are compatible with Astropy objects (such as coordinates and time objects). 


## Using setup.py

** Since the preview version of the AstroScheduller Package is not yet published into the PyPi, `setup.py` can be used to install the package. ** 

Firstly clone the project from the Github before to install AstroScheduller with the `setup.py`:
``` {shell}
git clone https://github.com/xiawenke/AstroScheduller.git
```

Switch to the `AstroScheduller` directory:
``` {shell}
cd ./AstroScheduller
```

Run the installation:
``` {shell}
python setup.py install
```

Once the installation process completed, you may test the package by the following commands to see if it works:
``` {shel;}
(base) wenky@Wenkys-MacBook-Pro GitHub % python
Python 3.x.xx
Type "help", "copyright", "credits" or "license" for more information.
>>> import astroscheduller
>>>
```

So far you have completed the Python part of the installation; the GoLang part of the AstroScheduller (called the `AstroSchedullerGo`) is not usually included in the Python package. The pre-build version of the AstroSchedullerGo Module is usually automatically download from the Github as the package been imported, if **there is a pre-build version available**. 

See [Install the AstroSchedullerGo Modules]() for more information, if errors such as *"The pre-build version of the AstroScheduller Module is not available"* is reported. 

### Install the AstroSchedullerGo Modules
So far, several pre-build version of AstroSchedullerGo is provided, even though they are not guaranteed to be perfectly work on all the devices and platforms. 

To check if a pre-build version of the module is available, using the following scripts: 
``` {python}
import astroscheduller as ash
ash.core().update()
```

The AstroSchedullerGo Module will be download if a pre-build version is found; otherwise, an exception *"The pre-build version of the AstroScheduller Module is not available"* will be reported. 