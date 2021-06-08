The app can also be run locally. 
The advantage of running locally is that sound and TCP-support for MR-Clock can be activated.
Currently, only source code distribution is supported. 

You need a computer that is connected to a local Wi-fi.

### Source code installation
In order to run the clock from source code, do the following steps:

1. Download and install [NET Core 5.0 SDK](https://dotnet.microsoft.com/download/dotnet-core). 
Select the version appropriate for your operating system. 
You can run .NET on many different operating systems, not only *Windows*, but for example *Raspberry Pi*.
2. Clone or pull the [source code](https://github.com/tellurianinteractive/Tellurian.Trains.ModuleMeetingApp.git) to a local folder on your computer.
3. Go to the folder **App/Server** (and <u>not</u> *Clock.Server*), open a command prompt there and execute the following command:

```
    dotnet run --urls http://0.0.0.0:5000
```
> The app will be compiled and then started. It can take a while. Ignore any warnings that show up in the command window when starting.
> 
> External access to the app over HTTP and TCP-support for MR-Clock may require require permissions in your firewall. 
> If you not being prompted, 
> see the **Appsettings.json** for which port numbers that are used for polling and broadcast.

4. After the App server is started, open a web browser and surf to http://localhost:5000. 
The client App will be downloaded and started automatically.
5. Other users surf to your computer's external IP-address and same port number, for example to http://192.168.0.182:5000.


> During client app loading, a special page is shown. 
> If that page don't disappear after max 30 seconds, your browser doesn't support Web Assembly.

### Binary installation
> NOTE! This is an advanced topic. You should have some experience with building and deploying NET 5.0 apps.

.NET Core can run om many platforms with or without having .NET installed on beforehand. 
This creates too many different deployment options to produce and deploy for direct download.
Instead, you can create binary distributions of choice.

First, do the **source code installation** described above.
After that build a self-contained executable, that runs on other computers without having .NET installed on beforehand.

In order to run the commands below, you need to have the .NET Core 5.0 SDK installed on your build machine. 
The commands must be run with a command prompt opened in folder **App/Server** (and <u>not</u> *Clock.Server*). 

> Build for Windows
```
     dotnet publish -c Release  -p:PublishProfile=WindowsExe 
```
The build output for the example above will be located in subfolder **bin\Release\net5.0\win-x64\publish**.

The built app folder can just be copied to any other machine with same architecture and run there without having .NET installed.

For more information, or if you want to build for macOS or Linux, 
see https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-publish.

## Settings
The default settings for the clock server is *appsettings.json* located in the **App/Server**-folder.
Change the appropriate settings as needed, for example *StartTime*, *Duration* and *Speed*.
You can also enable sound and TCP *Polling* and/or *Multicast* support for *MR-Clock*.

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
    },
    "Polling": {
      "IsEnabled": false,
      "PortNumber": 2500
    },
    "Multicast": {
      "IsEnabled": false,
      "IPAddress": "239.50.50.20",
      "PortNumber": 2000,
      "LocalPortNumber": 0,
      "IntervalSeconds": 2
    }
  }
}

```