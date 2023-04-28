The **Clock App Server** can also be run locally. 
The advantage of running locally is that sound can be activated, 
and it is also an option if you cannot (or don't want to) access the Internet.

To run the **Clock App Server** locally, you need a computer that is connected to a local Wi-Fi. 
Other users of the clock then connect to this Wi-Fi.

# Ready-made installations
From April 2022 there are readymade deployment bundles of the **Clock Server App** for the most common platforms.
These does <u>not</u> require .NET to be installed beforehand, just download and run.

You can download them from [the deployment folder](https://onedrive.live.com/?id=DF287081A732D0D8%21300720&cid=DF287081A732D0D8). 
Select the appropriate folder for the *operating system* you will run by clicking on the circle upper right of the folder icon, 
and then click the *download* icon in the menu bar. 
The folder will be downloaded as a ZIP-file.

Unzip the folder on the computer where you will run the **Clock Server App**,
and then open a command prompt in the folder.

On Linux-based operating systems (also macOS and Raspberry Pi) you need to grant execute access:

```
chmod +x Tellurian.Trains.MeetingApp.Server
```
You start the application with the following command:
````
./Tellurian.Trains.MeetingApp.Server --urls http://0.0.0.0:5000
````
You can change the port number 5000 to something else if you want, for example if the port number is already in use.

You can also add the listening url in the *appsettings.json*. Add the following line after the first opening brace and don't forget the trailing comma:
````
"Urls": "http://0.0.0.0:5000",
````
Now you can start the app without the **--urls** parameter.

## Client access
Users should open a browser window and enter http://*your computer's IP address*:*port number*. 
Example: the computer running the server application has IP 192.168.1.2 and you have configured access through port 5000, 
then clients should enter *http://192.168.1.2:5000* to get the client application. 

## Ready-made installations for other platforms?
If you want a deployment of the **Clock App Server** for another platform, please open an [issue](https://github.com/tellurianinteractive/Tellurian.Trains.ModuleMeetingApp/issues) and describe your platform with *operating system* and if it is *32 or 64 bit version*. Today .NET runs on almost every platform.


# Settings
Regardless of how you deploy the **Clock Server App**, the settings are the same. 
You only need to change the settings if you want other defaults at startup or if you want to activate sounds for stopping and starting the clock.
You can change all clock settings for your specific clock in the *Clock Administration* page in the client app. 

The default settings for the clock server is *appsettings.json* located in the **Server**-folder.


```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "ClockServerOptions": {
    "Name": "Demo",
    "Password": "password",
    "StartTime": "06:00",
    "Duration": "15:00",
    "Speed": 5.5,
    "TimeZoneId": "Central Europe Standard Time",
    "Sounds": {
      "PlayAnnouncements": false,
      "StartSoundFilePath": "Sounds\\Ringtone.wav",
      "StopSoundFilePath": "Sounds\\Ringtone.wav"
    }
  }
}

```