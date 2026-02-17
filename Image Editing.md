The 4D-Viewer offers basic image editing functionality. Most of the features listed on this page modify _all images_ in the currently opened project; Their utility mainly lies in making adjustments that are needed across an entire recording, not just a single image. An exception to this are **Markers** - they offer a greater deal of control over the image range that they appear in, as their primary use case is highlighting features present in only a subset of images. Marker functionality will be explained in greater detail below. 

All features mentioned on this page support Undo/Redo via `Ctrl-Z` and `Ctrl-R` (or `Command-Z` and `Command-R` on MacOS). They are saved in various JSON files under `$HOME/4DViewer/<project_name>`. When the application is closed, it saves any changes made to these values to the correct file; You also have the option of manually saving them using `Ctrl-S` if you would like to stay on the safe side.

# The "Edit" Tab
This is the first tab of the tabbed pane visible to the left of the image viewer. It contains all of the "basic" features which modify the entire workspace mentioned above:

[<img src="./images/editing-features.png" alt="A screenshot of the upper half of the 'Edit' tab.">](./images/editing-features.png)

- **Mirror Horizontally/Mirror Vertically**: Allows you to mirror all images along the X- or Y-Axis.
- **Brightness**: Scale from 0% to 200%, default 100%. Allows you to brighten or dim all images as needed.
- **Contrast**: Scale from 0% to 200%, default 100%. This value is used to scale color values of the images to increase or decrease contrast between them.
- **Zoom**: Scale from 100% to 500%, default 100%. Note that the image remains centered within the image area while zooming.
- **Rotation**: Integer Range from 0° up to 359° determining a rotation transform to apply to all images. Note that this may sometimes cause the corners of the images to be cut off.
  - For **90-Degree Rotations**, there are shortcuts provided both in the top menu bar (In the section "Edit") as well as via the keyboard shortcuts `Alt+Shift+Right` (For a 90-degree clockwise rotation) and `Alt+Shift+Left` (For a 90-degree counterclockwise rotation). You may also want to take a look at the [[Index Of Menu Bar Elements]].

Apart from these editing features, the tab also contains a snapshot counter, a button which allows you to take a snapshot of the currently displayed image, and one that allows you to jump to the directory in which snapshots for the current projects are saved in your operating systems' default file explorer:

[<img src="./images/snapshot-buttons.png" alt="A screenshot of the lower half of the 'Edit' tab.">](./images/snapshot-buttons.png)


# The "Markers" Tab
Markers are a utility to highlight and keep track of cell developments visually. They come in various shapes (Rectangles, Ellipses, Triangles and Arrows), can be labeled, work as anchors and can be edited in an intuitive manner.

## Creating a Marker
To insert a Marker into an image, first press the button "Add New Marker To Current Image" on the bottom of the "Markers" tab. You will be met with a dialog window looking like this:

[<img src="./images/new-marker-dialog.png" alt="A screenshot of the 'New Marker' dialog." />](./images/new-marker-dialog)

Here it is possible to choose the appearance of the marker (via the "Kind" and "Color" selection fields) as well as specify the time range the marker should be visible for. Note that the two input fields expect frame indices, though the corresponding time will be displayed next to them to aid with orientation. *None of these values are final*; the dialog can always be accessed again later.

Once you have confirmed the creation of the marker, it should appear in the top left corner of the image viewer, and an additonal view should have been added to the "Markers" tab:

[<img src="./images/marker-info.png" alt="A screensot of the 'Edit' section for a singular Marker.">](./images/marker-info.png)

## The Marker-View
This view contains four major components (from left ro right):
1. **The Name/Label of the marker**: this is an editable text field. To change a markers' label, simply edit this text field and press `Enter` to make your changes visible.
2. **The "Jump to Marker" button**: when clicked, this will automatically navigate to the first frame this marker is visible in. This lets you use markers as "bookmarks" for frames.
3. **The "Edit Marker" button**: this button opens the same dialog seen during initial marker creation, allowing you to adjust shape, color and time range.
4. **The "Remove Marker" button**.

## Moving, Resizing and Rotating Markers
It is possible to manipulate the position and size of markers the way you might do it in a simple image editing or office software. To do this, first move your mouse above the label of a marker. The cursor should now change shape to look like a hand:

[<img src="./images/hover-marker.png" alt="A screenshot of the mouse cursor hovering above a marker's label.">](./images/hover-marker.png)

If all you want to do is move the marker, you can do so by **holding down** your left mouse button and dragging the marker to its desired position. If you want to rotate or adjust its size, you can **double-click** the label, which will cause eight white points to appear along the markers' edges, along with a ninth point above its center: 

[<img src="./images/resize-marker.png" alt="A screenshot of a marker in 'resize' mode."/>](./resize-marker.png)

Dragging these eight points around will resize the marker. The ninth point allows you to rotate the marker around its own axis. Once you have made all adjustments you wanted, you can exit this "resizing mode" by simply clicking anywhere on the image that isn't your marker, which will make the nine points disappear.

**Note**: Since markers in the shape of an arrow have both their size and their direction defined by only two points, it would be superfluous to "rotate" or "resize" them. Instead, you can freely move around the arrow's base and tip to control size and direction after double-clicking on the labeling.

