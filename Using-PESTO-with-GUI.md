## Using the GUI

Using **PESTO** with a **GUI** doesnt require any extra installation.  The executable _PESTO.exe_ (from the **PESTO-GUI** directory) must be copied to the _master computer_ and it can be executed by "**double-click**" on it.

After starting _PESTO.exe_ a window will appear, asking for two arguments:

![](https://github.com/AIT-IES/PESTO/blob/master/doc/img/gui.PNG) 

* _PESTO-master\master.py_ will start the whole process (without a GUI, _PESTO-master\master.py_ will be executed from the Command Line)
* _settings file_ is the _.json_ file with all the arguments needed by **PESTO** ([[more Information|https://github.com/AIT-IES/PESTO/wiki/Running-PESTO#settings-file]])

Clicking on _start_ will execute _PESTO-master\master.py_ and the Simulation starts, with the _master-output_ written in the **GUI**. 

![Starting PESTO with GUI (1 Client)](https://github.com/AIT-IES/PESTO/blob/master/doc/img/guirun.PNG)

### The way, it was created

The source code of **PESTO.exe** is located in the **PESTO-GUI** directory (_PESTO.py_). 

_PESTO.py_ uses [Gooey](https://github.com/chriskiehl/Gooey) to generate the GUI.

To create the executeble _PESTO.exe_ we used [PyInstaller](http://www.pyinstaller.org/) with the following settings:

`pyinstaller --onefile --windowed pesto.py`
