### All content does not fit on screen
When running on screens to display the clock in the hall, on some screens all content may not fit. Check the following solutions:
- In *settings*, check the *display time maximized*, and save.
- It is recommended to run the clock in browser full-screen mode.
- If full-screen 100% does not solve the problem, you can scale down your browser window until all content fit, but still run full-screen mode.

### Must I have a local Wi-Fi to run the clock?
No, you don't need to set up a Wi-Fi router. The clock is accessed through your mobile phone's Internet connection, either directly or using it as a hotspot Wi-Fi for your computer. If public Wi-Fi with Internet access is available at the venue, you can use that too. 
Only if there is no Internet access at all, you need to run the clock server locally.

### Can I run the clock locally?
If you for some reason cannot use Internet, you need to run the clock server app on a local computer. 
Read more on how in [Local Installation](Local-Installation).
If you want other participants to have access the clock, you have to bring a Wi-Fi router, and clock users must connect their device to the same Wi-Fi. 

### How do I display the clock on several screens?
To display the clock in the hall, there are several options that can be combined:
- Connect to a single computer and use a VGA/HDMI-splitter to connect screens that displays in different directions.
- Use several computers with one screen each, they can then be placed optimal around in the hall.
- Also let users connect with their smartphones, tablets or computers to display the clock where they find convenient.
### Is there only a Demo clock?

No, you can create and name new clocks. Follow these steps:
1. Start the [**App**](https://telluriantrainsclocksappserver.azurewebsites.net/).
1. Ensure that you have registeret a *username* under **Settings** and saved it.
2. Select **Clock administration** in the menu.
3. Click **Create New** and you get suggestions for the new clock name and passwords.
6. Change the settings that you want.
7. Click **Save**. Now you are an administrator of your own clock!

### I get 'wrong client version, please update'
Browsers sometimes cache pages. In this case you must make a *hard reload* to get the latest version.
In most browsers, hold down SHIFT-key and reload the page.
If you have installed the app as an icon on your homescreen, you first need to uninstall it.
Then you do a *hard reload* and may install the new version on your homescreen.

### Can users interfere with each other?
The short answer is NO.
Each user runs the app locally in their browser. 
A user will see the app in their preferred language as defined by their browser settings.
All user settings are stored locally on the user's device.

### Can anyone stop and start the clock?
Its up to the *clock administrator* to decide. 
Without setting a *user password*, anyone can stop and start the clock.

There are two password for a clock: 
the *administrator password* that only the *clock administrators* should know, and
the *user password* that the administrator can decide to tell only those users
that may stop and restart the clock.
A user must also provide a *reason* why the clock is stopped.

Regardless of if the *user password* is set or not, 
only the *clock administrator* can initially start the clock.
Also, only the *clock administrator* can restart the clock after a *pause*.

### Can I restart the clock in the middle of a session?
Yes. This may happen if you have to re-create your clock during a session.
First, fill in all clock settings including the original start time.
Next to the *Game start time* you find the field *Continue game from this time*. 
Enter the desired time and click **Apply**. Now the clock will start at this time.

### Can I change the clock speed when the clock is running?
Yes, just change it and then confirm by clicking **Apply**.

### What if we want to use several clocks at the same time?
Any person can create a new clock with a unique name,
and become *administrator* of that clock.
Each such clock runs completely independent from each other.
It is recommended to always create a new clock at any meeting,
and not use the *Demo* clock.

User can see available clocks and select which clock to display in the app.
This is made on the *Settings* page in the app.
Once saved, the app remembers the selected clock next time
the user starts the app in the same browser.

### There is no *start* button
In order to start/stop the clock, a user must fill in the form **Settings**:
- Name of user or station 
- The clock's administrator- or user password
- Select the clock to display. 
- Uncheck the *display maximized time* check box.
- Click **Save** and return to clock.

### I want to use an analogue clock
From version 3 you can now display a typical analogue *Railway Clock* 
by selecting display mode *Analogue* in the apps settings.

There is also a [tested solution](https://github.com/fjallemark/ClockPulseService) with software to control real analogue pulse drivern clocks,
based on [these discussions](https://github.com/tellurianinteractive/Tellurian.Trains.ModuleMeetingApp/discussions/44). 

### My clock has disappeared!
The *cloud version* runs in a free hosting site and becomes
inactive after some time.
When someone starts the app after this happens,
all clocks but the *Demo* clock is gone.
Clocks also disappears after an update of the *cloud version*.
As long as any *client* is active, your *cloud clock*
will also be active.

### We want to run the server locally
There are a few reasons to run the **Clock Server App** locally:
* Bad mobile internet coverage in the hall.
* Firewall that prevents the use of the cloud clock.
* Not want to force users to consume their surf pot.

Read more about [how to run the **Clock Server App** locally](Local-Installation).

> NOTE: A drawback running the clock locally usually is that mobile devices have to use the local Wi-Fi
which disable the user's internet access. 
Most mobile phones cannot use local Wi-Fi and mobile internet at the same time.

### We want to use other clocks!
First, reconsider the need for other clocks. This clock:
- runs on any device with a modern web browser.
- has a number of features that are not supported on other clocks.
- has both digital and analogue clock display modes.
- has support for the most common FREMO languages.

If you still want to use other clocks there are a number of options:
- Integrate the other clock by getting time/status from the [open API](https://fastclock.azurewebsites.net/openapi/index.html).
For example, integrations has already been made with JMRI.
Read the [open API guidelines](https://github.com/tellurianinteractive/Tellurian.Trains.ModuleMeetingApp/wiki/API-Guidelines) to learn how.

### Integrating Analogue Clocks 
These clocks ticks by sending electrical pulses for each minute.
When resetting time when starting a new game, *fast pulsing*
the clock to the session start time.
There is a ready made and tested solution for this purpose called [Clock Pulse Service](https://github.com/fjallemark/ClockPulseService) with software to control analogue pulse driven clocks, 
for example the FREMO RUT clocks.

### It's not working!
The **Clock App** has been thoroughly tested and used at meetings without
any problems.
If you have trouble getting it to work, it is probably caused by some
mistake you made. Please, consult the documentation again.

An *real* error is often indicated in bottom of the web browser window.
The *error* is often logged in the *console* window of the web browsers
development tools.

If you find that the **Clock App** misbehaves, you are welcome open an issue at
[the Clock App GitHub repository](https://github.com/tellurianinteractive/Tellurian.Trains.ModuleMeetingApp).
