The GUI provides different areas to manage the workspace. In the center the viewed 
data can be arranged. At the sides the tool windows are placed. Every window can be 
rearranged by dragging it and it is also possible to drag every window out of the 
application. The tools are manageable through the menu bar at the top. At the 
bottom the status bar provides relevant information.

The application is build upon plugins. The primary type are viewer plugins 
(such as a solar map), which are responsible for visualizing the data. Every tool within the application 
is provided for certain viewers and/or data types. The tools are only active if a 
supported type is active. The active viewer is marked active by ``>>`` in the title bar.

The subsections contain detail information on the individual tools and viewers. 
An overview is provided below.

![Application Overview](./images/app.PNG)

# Tool Overview

Tool | Description | Input Parameters | Supported Viewers | Supported Data Type
:---:|:---:|:---:|:---:|:---:|
Save | Save the active viewer data as Solar-Viewer-Project. | | ANY | ANY
Export FITS | Export the active viewer data as FITS file. | | ANY | SunPy Map
Export Image | Export the active viewer as image. | **Filepath**(input): the path to the file<br><br>**DPI**(spinner): the selected resolution (dots per inch)<br><br>**Transparent Background**(checkbox): use transparent background instead of white  | Matplotlib | ANY
Rotate | Rotate the data. | **Angle**(spinner): the rotation angle in degree | ANY | SunPy Map
Crop To Current View  | Crop the data to the currently zoomed part. | | Matplotlib | SunPy Map
[Plot Settings](./Common-Tools#plot-settings) | Manage the visualization settings. | **Colorbar**(checkbox): draw a colorbar<br><br>**Grid**(checkbox): draw grid lines<br><br>**Limb**(checkbox): draw solar limb<br><br>**Mask Solar Disk**(checkbox): remove solar disk from plot<br><br>**Contours**(checkbox): draw contour lines accourding to specified levels<br><br>**Levels**(input): contour lines in percent of the maximum value | Matplotlib | SunPy Map
[Profile](./Common-Tools#profile) | Extract pixel values along a defined line. | **Horizontal**(radiobutton): extract along horizontal line<br><br>**Vertical**(radiobutton): extract along vertical line<br><br>**Free Line**(radiobutton): select points that are joined by straight lines, pixels are extracted along this line | Matplotlib | SunPy Map
[Data Highlighting](./Common-Tools#data-highlighting) | Mark points in the image. | **Export**:save selection to file<br><br>**Import**: load previously stored file<br><br>**Marker Colour**(color-selection): choose the color of the dots<br><br>**Text Color**(color-selection): chooose the color of the numbers | Matplotlib | SunPy Map
[Overlaying](./Common-Tools#overlaying) | Change the stacking order and transparency of the single maps in a composite map. | **Z-Order**(spinner): stacking order, starting with the lowest<br><br>**Alpha**(spinner): visibility in percent, 100% equals to opaque<br><br>**Levels**(input): only show as contour lines, levels in percent of the maximum value | Matplotlib | SunPy Composite Map
[Contrast](./Data-Manipulation#contrast) | Clip the value range, which results in a contrast increase. A Histogram of the value distribution is generated. | **Min**(spinner): minimum value, every value below will be clipped<br><br> **Max**(spinner): maximum value, every value above will be clipped<br><br>**Adjust Min/Max**: set the value range to its full span<br><br>**Adjust Average**: set the maximum value to three times the standard deviation above the mean<br><br>**Adjust Peak**: center the value range around the maximum value<br><br>**Color Clipped Values**(color-selection): colorize clipped values above and below the limit | Matplotlib | SunPy Map
[Adjust Data](./Data-Manipulation#adjust-data) | Clip the value range permanently. Data preparation for further manipulation. | **Clip Below**(input): minimum value, every value below will be removed<br><br>**Shift to Value**(input): shift the minimum to the specified value, the spacing stays the same <br><br> **Clip to Range**(input): remove values above and below the limits | ANY | SunPy Map
[Normalization](./Data-Manipulation#normalization) | Change the Normalization method of the image (linear, logarithmic, stretching function). | **Normalization**(selection): the normalization method (specific parameters become visible after selection) | Matplotlib | SunPy Map
[Color Map](./Data-Manipulation#colormap) | Change the color map of the image. | **Colormap**(selection): the color definition for the value range<br><br>**Color Clipped Values**(color-selection): colorize clipped values above and below the limit | Matplotlib | SunPy Map
[FFT-Filter](./Data-Manipulation#fft-filter) | Apply FFT highpass, lowpass or bandpass filter. Enhance features of selected spatial scales | **Highpass**(input): percent of the maximum frequency, frequencies below are filtered<br><br>**Lowpass**(input): percent of the maximum frequency, frequencies above are filtered<br><br>**Filter**(selection): the used filter (ideal, Butterworth) | ANY | SunPy Map
[Wavelet-Filter](./Data-Manipulation#wavelet-filter) | Wavelet decomposition with truncation of small wavelet coefficients. | **Wavelet**(selection): wavelet (family + specific wavelet) and level for the decomposition<br><br>**Sigma**(spinner): noise value for threshold calculation (= sigma * sqrt(2 * log(data_size))) | ANY | SunPy Map
[Derotation](./Data-Manipulation#derotation) | Adjustment of maps in a composite map according to the times. | | ANY | SunPy Composite Map
[Coalign](./Data-Manipulation#derotation) | Adjustment of maps in a composite map by matching features. | | ANY | SunPy Composite Map
SNR | Estimate the signal to noise ratio | | Matplotlib | SunPy Map 

Data independent tools:
* [VSO Interface](./Download-Interfaces#virtual-solar-observatory)
* [HEK Interface](./Download-Interfaces#heliophysics-events-knowledgebase)
* [Data Manager](./Download-Interfaces)
* Change Database Settings
* Error Log

# Section Overview

* [Installation](./Installation)
* [Download Interfaces](./Download-Interfaces)
* [Viewers](./Viewers)
* [Common Tools](./Common-Tools)
* [Data Manipulation](./Data-Manipulation)