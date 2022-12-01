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

# Advanced alternatives

## Source code installation
> NOTE: Source code installation is only for use on a development computer.

In order to run the clock from source code, do the following steps:

1. Download and install [NET Core 6.0 SDK](https://dotnet.microsoft.com/download/dotnet-core). 
Select the version appropriate for your operating system. 
You can run .NET on many different operating systems, not only *Windows*, but also *MacOS* or *Linux*.
2. Clone or pull the [source code](https://github.com/tellurianinteractive/Tellurian.Trains.ModuleMeetingApp.git) to a local folder on your computer.
3. In order to create a runnable program, in addition to the .NET 6.0 SDK you need to install required workloads. 
Go to the folder **Server**, open a command prompt there and execute the following command:
```
dotnet workload restore
```
Read more about [required tooling](https://docs.microsoft.com/en-us/aspnet/core/blazor/tooling) for building .NET Blazor Web Assembly application

4. To build and run the server app, go to the folder **Server**, open a command prompt there and execute the following command:

```
dotnet run --urls "http://0.0.0.0:5000;https://0.0.0.0:5001"
```
> The app will be compiled and then started. It can take a while. Ignore any warnings that show up in the command window when starting.

> You may get an error about using **https** if there is no SSL-certificate on your computer. Then you have to use **http** only.

5. After the App server is started, open a web browser and surf to http://localhost:5000. 
The client App will be downloaded and started automatically.
5. Other users connects to the local Wi-Fi and surf to your computer's external IP-address and same port number, for example to http://192.168.0.182:5000.

> During client app loading, a special page is shown. 
> If that page don't disappear after max 30 seconds, your browser doesn't support Web Assembly.

## Create your own binary installation
> NOTE! This is an advanced topic. You should have some experience with building and publishing NET-apps.

.NET can run om many platforms with or without having .NET installed on beforehand. 
This creates too many different deployment options to produce and deploy for direct download.
Instead, you can create binary distributions of choice.

First, check out the **source code** from GitHub.

After that publish a self-contained executable, that runs on other computers without having .NET installed on beforehand.
This is an example how to produce a deployable executable for Linux on ARM processors:
````
dotnet publish -r linux-arm
````
Read more in the article [.NET application publishing overview](https://docs.microsoft.com/en-us/dotnet/core/deploying/) and
the command [dotnet publish](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-publish) 
on how to create a runnable program on *Windows*, *Mac* or *Linux*. If you want to run on *Raspberry Pi*, read [this article](https://docs.microsoft.com/en-us/dotnet/iot/deployment) first.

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