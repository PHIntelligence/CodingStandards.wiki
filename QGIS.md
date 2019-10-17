## Settings keys
Get a list of all QGIS settings keys from the python console:
```python
print('\n'.join(QSettings().allKeys() ) )
```
Copy the list into Excel to search for specific keys.

To see what the current value of a key is:
```python
QSettings().value('browser/favourites')
```

## Startup script example
For QGIS 3.6, the script will be here: C:/Users/%username%/AppData/Roaming/QGIS/QGIS3/startup.py
```python
from qgis.PyQt.QtCore import QSettings
from datetime import *
import shutil
import os
 
# get the latest version of statup.py
src = '//ServerName/Folder/Folder/StartUpMaster/startup.py'
usr = os.environ['username']
dst = 'C:/Users/' + usr + '/AppData/Roaming/QGIS/QGIS3/startup.py'
now = datetime.now()

# Update this script from the master copy
# The changes will take effect the next time QGIS is launched
shutil.copy2(src, dst)
 
# User variables
QSettings().setValue('variables/os_copyright', "\xa9 Crown Copyright and database right " + str(now.year) + ". Ordnance Survey")

# Layout template path
QSettings().setValue('core/Layout/searchPathsForTemplates', '//ServerName/Folder/Folder/TemplateFolder')
 
# Network settings
QSettings().setValue('proxy/proxyEnabled', True)
```

Batch file to perform the initial install:
```bat
xcopy //ServerName/Folder/Folder/StartUpMaster/startup.py C:\Users\%username%\AppData\Roaming\QGIS\QGIS3\ /Y 
```