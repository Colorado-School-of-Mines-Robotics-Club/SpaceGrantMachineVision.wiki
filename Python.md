### Installation
Download the latest Python 3 release from [python.org](https://www.python.org/downloads).  
Python may function fine without these exact settings, but these will work best.  
  
On the initial install page select both checkboxes at the bottom and press *Customize Installation*.
[[./images/Python_Setup_1.png|Python Setup 1]]  
At the very least make sure *pip* is selected, but I see no good reason to not select them all.  
[[./images/Python_Setup_2.png|Python Setup 2]]  
Again, make sure the settings are selected like below.  
[[./images/Python_Setup_3.png|Python Setup 3]]  
At the end of the installation, **DO** press *Disable path length limit*.  
[[./images/Python_Setup_4.png|Python Setup 4]]  
  
Python should now be usable, but a restart may be required for the commmands to work in a terminal session.  

### Installing Libraries
Packages can be installed with `pip3 install <library>`. To install all the packages for this project, use `pip3 install -r ./requirements.txt`. NOTE: On Linux packages should be installed as root (with `sudo`).  

### Running our code
To run our robot code use `python3 ./Source/main.py`.  
