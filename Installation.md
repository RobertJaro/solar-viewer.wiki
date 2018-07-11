This application is python based. The primary modules are PyQt (GUI) and SunPy (logic).
Before installing this application make sure that these components are properly working. 

The easiest way to install all components is by using the anaconda distribution ([https://www.anaconda.com/download/](https://www.anaconda.com/download/)).
Most of the required modules are already included in this distribution, to proceed with another Python distribution make sure that all modules are available.

### Install SunPy

Using Anaconda:
```
conda install -c conda-forge sunpy
```
Using pip:
``` 
pip install sunpy[all]
```

### Install PyQt5


PyQt5 should be already installed in the anaconda distribution, if not use: `conda install pyqt`.
Make sure that the PyQt version is at least 5.10. To ensure that the newest version is installed execute: `pip install pyqt5 --upgrade`.

Using pip:
``` 
pip install pyqt5
```

### Install Application

Download the project (or clone the repository).
In the project root directory execute:
```
python setup.py install
```

Afterwards the executable can be found in the scripts or bin folder of your Python installation (e.g.: ...\Anaconda3\Scripts\solarviewer.exe).

**For additional installation information see:**

* Anaconda: [https://conda.io/docs/user-guide/install/index.html](https://conda.io/docs/user-guide/install/index.html)
* SunPy: [http://docs.sunpy.org/en/stable/guide/installation/index.html]([http://docs.sunpy.org/en/stable/guide/installation/index.html])
* PyQt: [http://pyqt.sourceforge.net/Docs/PyQt5/installation.html](http://pyqt.sourceforge.net/Docs/PyQt5/installation.html)
