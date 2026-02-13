Generally, all settings and configuration values belong to either of two categories: First, global settings, which can be edited via the "Settings" menu, and second, per-project configuration values which are edited from different places in the GUI.

# Global Settings
To access the global settings, press `Ctrl+,` (on Windows/Linux) or `Command+,` (on Mac). Alternatively, you can open the settings dialog via `Window > Settings...` in the application's menu bar. You will then be presented with the following dialog:

[<img alt="A screenshot of the 'Settings' dialog." src="./images/settings-dialog.png">](./images/settings-dialog.png)

## Appearance of User Interface
- **Language**: Currently, English and German are supported.
- **Theme**: Choose between Light and Dark mode
- **Font Size**: Choose the font size for the UI. Must be a value between 8 and 20.

## Directories
- **Look for Projects in**: Choose the starting point for the file dialog. No matter which option you choose, you will still be able to navigate to any file on your computer; However, depending on where you tend to keep your recordings, it may be convenient to tweak this option. Available starting points are:
  - **Filesystem Root (Default)**: Start searching at the root of the filesystem. Especially useful for accessing mounted ISO archives on Unix-like systems.
  - **My Home Directory**: Start searching in the current user's home directory (`C:\Users\Name` on Windows, `/home/Name` on Mac/Linux).
  - **Last Directory**: Start searching in the last directory you opened with the 4D-Viewer. If no such folder exists, this option will default to the System Current Working Directory.
  - **System Working Directory**: The "Current Working Directory" provided by the operating system. If you started the application from the command line, this will usually be the directory you ran the command in; Otherwise, the directory you end up in may vary between operating systems. This option is mostly useful for development and only has limited value in everyday usage.
- **Save Snapshots in**: The parent folder to save new snapshots in. This can be any directory you have write access to; For each project you open, 4D-Viewer will create a subdirectory with the same name as your project in this directory and store any snapshots you make here. 

## Behavior When Closing The App
- **Confirm Closing with a Popup**: Default is Yes.


