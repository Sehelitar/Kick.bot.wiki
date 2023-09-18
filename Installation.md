# Installation

To install this extension, [download the latest available release](https://github.com/Sehelitar/Kick.bot/releases/latest)
and copy all files into the ``dlls`` folder of your Streamer.bot installation.
Then, import ``actions.txt`` into Streamer.bot using the Import button in the top toolbar of the app.

![Import button](img/import_btn.png)

Now, go to the freshly installed action ``KickBot`` and edit the code sub-action.

![Edit sub-action](img/edit_subaction.png)

A new window will open. At the bottom, click on the ``References`` tab, do a right-click in the white box and click ``Add reference from file...`` and add both DLL.

![Add references](img/add_references.png)

![Refs added](img/references_added.png)

Then click on ``Compile`` and check in the ``Compiling Log`` tab that everything work as expected.

![Compile](img/compilation_res.png)

Click on ``OK`` to close this window. At this point, a Kick Login window should appear.
You just have to authenticate yourself on Kick, the window will close by itself once it's done.

A Windows notification will appear to confirm your authentication is successful. If you don't see the notification, check if they are not muted because of Windows' "Do Not Disturb" mode.

# Dedicated Bot Account

If you want to use a dedicated bot account with this extension, you will have to :

- Authenticate with your bot account on Kick
- Modify the C# code in the ``KickBot`` action to manually change your channel slug name. The slug name is what is shown in the browser URL when people join your channel. Ex: https://kick.com/your-channel-here

**Note** : You will have to do this everytime you update/re-import the ``KickBot`` action.

![Methods list](img/bot_account.png)

# Upgrades

Most upgrades are easy and require a simple DLL swap. Shutdown Streamer.bot and replace both DLL in the ``dlls`` folder with the new ones, then restart it.

Some upgrades might require to re-import an updated action that will replace the current one. You will have to follow the installation process again and add the missing references to make it work.

# Usage

Just add Kick triggers to your actions and see for yourself !

![Add a trigger](img/triggers.png)

All Kick triggers mimic Twitch triggers (as far as I could). Documentation for these can be found here: https://github.com/Sehelitar/Kick.bot/wiki/Triggers

To call any C# method, just add a ``Execute C# Method`` sub-action like this:

![Add C# Method](img/add_method.png)
![Methods list](img/methods_list.png)

C# methods documentation is available here: https://github.com/Sehelitar/Kick.bot/wiki/Methods
