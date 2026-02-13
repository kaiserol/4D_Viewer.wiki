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
  - **Filesystem Root (Default)**: Start searching at the root of the filesystem. Especially useful for accessing archives mounted under `/media` on Unix-like systems.
  - **My Home Directory**: Start searching in the current user's home directory (`C:\Users\Name` on Windows, `/home/Name` on Mac/Linux).
  - **Last Directory**: Start searching in the last directory you opened with the 4D-Viewer. If no such folder exists, this option will default to the System Current Working Directory.
  - **System Working Directory**: The "Current Working Directory" provided by the operating system. If you started the application from the command line, this will usually be the directory you ran the command in; Otherwise, the directory you end up in may vary between operating systems. This option is mostly useful for development and only has limited value in everyday usage.
- **Save Snapshots in**: The parent folder to save new snapshots in. This can be any directory you have write access to; For each project you open, 4D-Viewer will create a subdirectory with the same name as your project in this directory and store any snapshots you make here. 

## Behavior When Closing The App
- **Confirm Closing with a Popup**: Whether or not to ask for confirmation every time the program is closed. Closing a project will ask for confirmation no matter the value of this setting.

# Per-Project Configuration Values

## File Type And Name Settings
These settings are configurable in the "Open Project" dialog.
- **File Type**: Which image file type / extension to look for. Current supported file formats are JPEG, PNG, GIF and TIFF. Snapshots of project images will be saved in this format as well-
- **Time/Level Separator**: When opening a directory, 4D-Viewer generally expects the names of the image files to follow the pattern `[ST]xxxx[SL]xxxx`, where ST is the time separator, SL is the level separator, and the two numbers represent the indices of the frame and level to be assigned to the image, respectively. The default time separator is "X" and the default level separator is "L", so unless you modify these values, the application will look for files named `XxxxLxxx` as visible in the screenshot above. The frame and level indices are both zero-based, so `X0000L00` would be the first level of the first frame of the video. By modifying the time and level separator characters, you can make sure the program correctly recognizes image files.

## Units for Time and Level
These two options can be found in the "Navigate" tab on the left side of the UI. They determine the length of each frame as well as the thickness of each level; This information is then used to calculate the time and position to be displayed above the image viewing area. Currently, time is measured with a precision of 0.1s and thickness with a precision of 0.1μm. 

## Visual effects
These are per-project values for rotation, scaling etc. Refer to [[Image Editing]] for more information on them.

