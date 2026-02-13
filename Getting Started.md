The 4D-Viewer is written in the **Java** programming language and can thus be used on any major operating system, the only prerequisite being a Java installation supporting language version 20 or higher.

# Installing Java
First check whether you already have a supported Java version installed. For this, you first need to open a terminal:
- On Windows, press `Win + R`, type in "cmd", and hit "Enter"
- On MacOS, open the app `Terminal`.
- On Linux, start `bash` (Or whatever shell you may be using)

Now, enter `java -version` and hit Enter. If the command succeeds and prints a version number **>=20**, you may proceed to the next step. If not, you can install Java free of charge either from [openjdk.org](https://openjdk.org) or [oracle.com](https://www.oracle.com/java/technologies/downloads/).

# Downloading And Starting The 4D-Viewer
Once you have Java installed, you can simply download the latest 4D-Viewer `.jar` file from the [Releases](https://github.com/kaiserol/4D_Viewer/releases) page; There are no major platform differences here and you can simply start the application as you would any other. Alternatively, the file may always be opened from the command line with `java -jar ./4d_viewer_[VERSION].jar`.

Upon starting the application, you should be met with an interface that looks like this:

[<img alt="A screenshot of the 4D Viewer's starting UI" src="./images/default-ui.png">](./default-ui.png)

# Basic Usage
Next, you would want to open your sample for lineaging. If your images are provided in a ZIP folder or ISO archive, make sure to unpack/mount the archive first and take note of the files' location. Then, open a directory via the "Open Project" button: 


[<img alt="A screenshot of the 4D Viewer UI showing the 'Open Project' button." src="./images/open-project.png"/>](./images/open-project.png)


A dialog window allowing you to search for the image directory will pop up. In addition to the file picker, you will be given the option which type of images to look for (currently `PNG`, `JPEG`, `GIF` and `TIFF` are supported) and input fields letting you specify the "Time Separator" and "Level Separator":


[<img alt="A screenshot of the 4D Viewer UI showing the file selection dialog." src="./images/open-project-dialog.png"/>](./images/open-project-dialog.png)


When opening a directory, 4D-Viewer generally expects the names of the image files to follow the pattern `[ST]xxxx[SL]xxxx`, where ST is the time separator, SL is the level separator, and the two numbers represent the indices of the frame and level to be assigned to the image, respectively. The default time separator is "X" and the default level separator is "L", so unless you modify these values, the application will look for files named `XxxxLxxx` as visible in the screenshot above. The frame and level indices are both zero-based, so `X0000L00` would be the first level of the first frame of the video. 

Once you select a directory containing valid images, the software will open it and display the first frame.  You can now use the two scroll bars above and to the left of the image viewing area to navigate through the recordings:

[<img alt="A screenshot of the 4D Viewer UI showing a loaded project; The scrollbars for time and level are highlighted." src="./images/project-opened.png">](./images/project-opened.png)


If everything worked up until this point, then you have successfully installed the application! Next, you might want to try out customizing some [Settings] or the [Image Editing] features.
