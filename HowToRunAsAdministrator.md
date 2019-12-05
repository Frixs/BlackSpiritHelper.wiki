## How to run the application As Administrator

The application is deployed by configurable package developed by Microsoft. Which, by the way, offers a lot of functionality with very easy configuration, but also it has a disadvantage, because it is not intended for applications with administrator privileges.  
We have two options, how to run the application As Administrator.  

### 1. Force the administrator privileges with option within the application.
I have implemented solution for the situation.  
You can set, you want to force the application to start with the administrator privileges. Simply, it starts the application and if the application has not administrator privileges it creates a new process with the desired privileges and restart it automatically without noticing it.

### 2. Make your own shortcut (Advanced).
You can set the privileges in the exe file in Properties->Compatibility tab directly. But with this, you cannot run the application via the updater shortcut (**.appref-ms**).  
To run the application via updater, you need to follow these steps:  
1. Download prepared **.bat** file **[here](https://github.com/Frixs/BlackSpiritHelper/blob/master/Release/Black%20Spirit%20Helper.bat)**.
2. Edit the file in Notepad and make sure the path is correct.
    - The path should point to the shortcut of the application through which you are running the application.
    - You should have something like this:
```
start "Start Black Spirit Helper" "C:\Users\This\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Tomas Frixs\Black Spirit Helper.appref-ms"
```
3. Right click on the **.bat** file and select **Create shortcut**.
4. The created shortcut is that which you want to run if you want to run the application As Administrator.
    - Depending on your privileges in your computer, sometimes you only need to run the **.bat** file to run the application As Administrator.
    - You can also set an official icon to the shortcut: [red icon](https://github.com/Frixs/BlackSpiritHelper/blob/master/Production/BlackSpiritHelper/icon_red.ico?raw=true), [white icon](https://github.com/Frixs/BlackSpiritHelper/blob/master/Production/BlackSpiritHelper/icon_white.ico?raw=true).
5. Thanks to this process, you can right click on your new shortcut and choose **Run as administrator**.
    - I hope this helped.


Source: [How to run ClickOnce application As Administrator.](https://shulerent.com/2012/03/07/getting-a-poorly-designed-clickonce-application-to-run-as-administrator/)
