The solar viewer covers the basic tools expected from a modern scientific application.

* Open/Save project
* Export as FITS or image
* Zooming/Panning
* Manipulate view (i.e.: colorbar, grid, limb)
* Track history (undo)
* Rotate
* Crop image


The panning and zooming is available through the toolbar (which can be toggled
in the view menu). The last icon in the toolbar resets the view to its original zoom
level. When moving the mouse cursor the status bar at the bottom will show you
the corresponding coordinates (or the pixel position if no coordinates are specified).

![Overview](./images/overview.PNG)

# Plot Settings
**(View -> Plot Settings)**

To customize the visualization, additional components can be selected. This also affects
the exported images. It is possible to add a **colorbar**, **grid** and **limb** line.
To exclude the disk the **mask solar disk** option can be checked. To add **contours** to the
image the levels must be specified in percent.

![Customized Plot](./images/visualization.PNG)

# Profile
**(Tools → Profile)**

For the profile plot pixels are extracted along a defined line. There are three options
to select the line:

1. Horizontal - along the x coordinate of the image
2. Vertical - along the y coordinate of the image
3. Free Line - connection line of multiple selected points

In the image below a comparison of the three selection modes can be seen. By selecting
one option from the tool window, the mouse cursor changes to a selection tool in the
main content area. When selecting a line, a new plot is generated in the tool window.
For the free line selection multiple points can be selected, those get connected by a
line in order of selection, the plot will be updated with every additional point. To
save the profile result it is possible to right click the graph and save it as an image.

In the image a dopplergram from the HMI is shown. The colors already indicate the
dopplershift through the solar rotation. With the profile tool it is possible to visualize
the velocity depending on the longitude. In the fist image (horizontal profile) the
change in velocity towards the limb is clearly visible. In the second image (vertical
profile) the change is only due to movement on the solar surface. In the third image
a free line is drawn to neglect the region towards the limb.

Horizontal                 | Vertical                  | Free Line
:-------------------------:|:-------------------------:|:-------------------------:|
![](./images/profile_h.PNG)  |  ![](./images/profile_v.PNG) | ![](./images/profile_f.PNG)


# Data Highlighting
**(Tools → Highlight Values)**

This tool can be used to plot dots at regions of interest. After selecting the tool from the menu,
an indicator for the mouse position will be activated in the current viewer.
By clicking the image, data points will be selected.

![Highlight Values Tool](./images/highlight_values.PNG)

When the data is saved as image (File → Save Image), the points will also be visible
in the resulting file.
The selected data points are viewable in the list at the top, it contains the exact position
in sky coordinates and the selected value. By right clicking a point in the list the
remove option becomes visible. It is also possible to store the values to a local file or
load a previously stored file.
When working with different colormaps it is necessary to pick appropriate colors to increase visibility.
This can be achieved with the section at the bottom, here it is possible to change the text and dot color.

# Overlaying
**(View → Composite Map → Settings)**

For composite maps the data is superimposed in a single image (File → Open SunPy Composite Map).
To adjust the order and the transparency of the single maps this tool can be used.
The alpha values will be set to 50% for each map by default, the stacking order is defined
by the chronological order.
When activating the settings-tool a list of the involved maps is shown.
The overlay order and the transparency (alpha level) are adjustable.
Additionally maps can be represented as contours, by specifying the levels in percent.

![Composite Map Settings](./images/composite.PNG)
