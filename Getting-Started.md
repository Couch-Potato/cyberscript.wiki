## Getting started

### Using pre-compiled cyberscript
if you are running a fresh download of `cyberscript.exe` then you will first need to install it into your script development directory. To do so, just type the command `cyberscript install` after navigating in command prompt you your cyberscript project folder.
There you can create your project script. We have an example script that will allow you to download the latest update of cyberscript on runtime, use it if you want.
```batch
@echo off
var versionLocal "cyberscript version short"
var versionServer "cs.internet downloadString http://version.server/"
IF NOT var.verisonLocal==var.versionServer (
echo "Attempting to download cyberscript updates"
var updateResponse "cyberscript update short"
IF var.updateResponse=="false" (echo Update Failed!) ELSE (echo Update Successful)
) ELSE
(
echo Cyberscript is up to date!
)
echo Script started
pause
```
To run this script simply type in the same command window you had open earlier
```batch
cyberscript run script.bat
```
**This should be only used for debugging your script. When ready, continue on to make your script an executable.**

#### Compiling script to exe
To compile your script you should type the following command
```batch
cyberscript compile script.bat myScript
```
Once it is done compiling (if you get errors, try, try again.)
Navigate to the "bin" directory and now you should see "myScript.exe". Its important that you do not include the exe file extension "myScript.exe" in the command as the output file would be "myScript.exe.exe"


