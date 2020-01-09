### Application is not starting when my computer starts.
Send log file to developers. You can locate it easily through the application settings.  
**BUT** most of the time, it is caused due to change of application startup shortcut location. The location may look something like this:
```
C:\users\<USER>\appdata\roaming\microsoft\windows\start menu\programs\tomas frixs\Black Spirit Helper.appref-ms
```
You must NOT change this path, because this path is used to start your application when your computer starts. That is how ClickOnce deployment from Microsoft works on computers.

### My user settings does not save!
Your user settings save every time you close the application in the correct way.

### I cannot see the overlay in the game.
The overlay works only in windowed mode. For games running in the fullscreen mode, it does not work. You need to run your game in Fullscreen-Windowed.

### The overlay is still opening in another screen.
The overlay opens in the same screen, where the main window of the application is located.

### I cannot click and move with the overlay.
To interact with the overlay, you need to hold **L. ALT** key.

### The overlay does not work in the game. I cannot interact with it.
Try to run the application **As Administrator**. See, for more info about **[How to run the application As Administrator](https://github.com/Frixs/BlackSpiritHelper/wiki/HowToRunAsAdministrator)**.