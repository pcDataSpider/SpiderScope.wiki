#Installation

###Windows

1. Download the zip archive from ~~[here]()~~
2. Unzip the archive to your desired install directory. This can be anywhere on your computer.
3. Double click on DataSpider.exe to run the software.

#####Create a Shortcut

1. Right click on DataSpider.exe
2. Select "Create Shortcut"
3. Move the new file to a new location, such as the desktop.  
4. Optionally rename the file as well

###Other Platforms

1. Install Python 2.7. Instructions for each platform can be found on the official [Python website](https://www.python.org/download/releases/2.7.6/).
2. Install wxPython. Instructions for each platform can be found on the official [wxPython website](http://www.wxpython.org/download.php) (Be sure to get the version for python 2.7)
3. Install PySerial. Instructions for each platform can be found on the official [PySerial website](http://pyserial.sourceforge.net/pyserial.html)
4. Install NumPy. Instructions for each platform can be found on the official [NumPy website](http://www.numpy.org/)
5. Clone the SpiderScope repository to your computer. ("Download ZIP" button on github)
6. If you downloaded the repository as a .ZIP archive, extract the files
7. open the file "main.py" with Python 2.7 to run the software. This step differs for each platform.

###Plugins

1. Create a folder named "Plugins" in the same directory as The Spider Scope software if it does not exist already.
2. Place any add-on modules into this new directory. 
3. Restart the Spider Scope software, or go to File -> Reload Plugins
4. Your plugin should now appear in the toolbar. The toolbar is organized based on the directory structure of the Plugins folder, with top level files apearing directly on the toolbar. 

### Notes

* due to regressions in the wxPython library, version wxPython 3.0.2 is unsupported. All code has been verified to work with version 2.8.12.1, which can be downloaded by visiting wxPython's [sourceforge page](http://sourceforge.net/projects/wxpython/files/wxPython/2.8.12.1/) and selecting the correct installer for your machine. Newer versions may work, however they have not been verified.