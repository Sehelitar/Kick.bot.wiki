# Installation

To install this extension, download the latest release available and copy all files into ``dlls`` folder of your
Streamer.bot installation.
Then, import ``actions.txt`` into Streamer.bot using the Import button in the top toolbar of the app.

If the installation is successful, a browser window will open. If not, check if the code in the imported action
can compile successfuly and have no missing references. All required references are in the ``dlls`` folder of SB,
no other download is necessary.

You just have to authenticate yourself on Kick, the browser window will close by itself once it's done.
A Windows notification will appear to confirm your authentication is successful.

# Usage

Just add Kick triggers to your actions and see for yourself !

![Add a trigger](img/triggers.png)

All triggers mimic Twitch events (as far as I could), so Twitch documentation for the corresponding triggers applies.
(see https://wiki.streamer.bot/en/Platforms/Twitch/Events)

And for the following C# methods, some arguments are required to be set before calling any of them. Here is how you call them :

![Add C# Method](img/add_method.png)
![Methods list](img/methods_list.png)