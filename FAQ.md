### Screen Display does not show anything!
Make sure the Windows' version of your system meets the app's [requirements](https://github.com/Frixs/BlackSpiritHelper/wiki/Installation).  
Make sure the window you try to capture is visible (not minimized).  
For more specific issues, contact the administrator and send him the app's log file that you can generate on the Preferences page.

### Screen Display works but the video-player is not showing in!
It is a common bug in the Chrome web browser. Try to enable/disable Hardware Acceleration, but the best solution to this and maybe the only one is to use a different browser. Opera GX and Firefox work great!

### What is my Windows version?
1. Open the Windows start menu by hitting the Windows key.
2. Open the settings menu by clicking the settings menu or by typing "Settings".
3. Go to the "System" category.
4. Open the "About" menu and scroll down -> you can see Windows Specification there.

### Application is not starting when my computer starts.
Send log file to developers. You can locate it easily through the application settings.  
**BUT** most of the time, it is caused due to change of application startup shortcut location. The location may look something like this:
```
C:\users\<USER>\appdata\roaming\microsoft\windows\start menu\programs\tomas frixs\Black Spirit Helper.appref-ms
```
You must NOT change this path, because this path is used to start your application when your computer starts. That is how ClickOnce deployment from Microsoft works on computers.

### My user settings do not save!
Your user settings save every time you close the application in the correct way (by clicking on the save button or the close button - cross).

### I cannot see the overlay in the game.
The overlay works only in windowed mode. For games running in fullscreen mode, it does not work, unfortunately. You need to run your game in Fullscreen-Windowed.

### The overlay is opening on another screen.
The overlay opens on the same screen, where the main window of the application is located.

### I cannot click and move with the overlay.
To interact with the overlay, you need to hold **L. ALT** key (by default). You can set your custom key on the Preferences page.

### The overlay does not work in the game. I cannot interact with it.
Try to run the application **As Administrator**. See, for more info about **[How to run the application As Administrator](https://github.com/Frixs/BlackSpiritHelper/wiki/HowToRunAsAdministrator)**.

### How to properly uninstall the app?
We are sad that you need to uninstall the application.  
Anyway, in the app's Preferences page on the bottom, you can see directories where the application's data are stored. First of all, uninstall the app in the correct way -> `Open the Windows' Control Panel -> Programs and Features -> uninstall the app here`. After that, check those directories and delete possibly located data there.