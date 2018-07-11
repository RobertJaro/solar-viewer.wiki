The application features various data manipulation tools, including the adjustment of the normalization, colormaps and contrast as well as filters. An advantage when using this application is to switch between different representations and apply various filters without much effort.

# Contrast Tool
**(Tools → Contrast)**

When displaying data it is often not necessary to take all data into account. Environmental
influences can result in high peaked or negative values which can be
neglected. Therefore the range of values can be clipped.
In the viewer application this is provided by the contrast tool.
For a better analysis of the data values, a histogram can be shown
by clicking the histogram button. In the bottom section the values above or below the cutoff can
be assigned to a specific color.

![Contrast](./images/contrast.PNG)

# Adjust Data Tool
**(Tools → Adjust Data)**

To cut the values from the data the Value-Adjustment-Tool can be used . The main intention of this tool
is to apply the contrast settings permanently to the data (e.g.: export as FITS).
Another application is to deal with negative values
(especially necessary when working with logarithmic norm). Those can be removed
either by cutting them off, or by shifting the scale.

Summarized the possible actions are:
1. Clip below a specified value
2. Shift the data values
3. Clip data to a specific range

# Normalization
**(Edit → Change Normalization)**

The representation of the image is in general not a true color image, but a false color
visualization depending on the data values. A mapping is required to assign each
value to a color, this is handled by two components, the normalization and the colormap.

The normalization is responsible for mapping the data to a certain range (x[0,1]).
There are various options to control the step width of the color mapping. The easiest
way would be a linear mapping, but in many cases this is not useful due to the
disparate scales in the data.

Both introduced normalizations are limited to a fixed scale. A much better solution
is an adjustable norm. This is achieved by a stretching function, which maps the
old data range to a new one ( z = f(x) ).

The application uses the AstroPy ImageNormalize. The possible normalization can be chosen from the
associated stretching functions.

Linear                     | Logarithmic               | ASINH
:-------------------------:|:-------------------------:|:-------------------------:|
![](./images/norm_linear.PNG)  |  ![](./images/norm_log.PNG) | ![](./images/norm_asinh.PNG)


# Colormap
**(Edit → Change Colormap)**

The function of the colormap in the value to color mapping process is to assign
the defined colors. There is a large amount of predefined colormaps available.
Through SunPy there is also a colormap for each supported instrument available, as
provided by the mission teams.
In the solar viewer application colormaps can be changed easily. Simply select and choose the desired colormap from the combobox.

When combining with the contrast adjustment, clipped values might be relevant. The color representation of those values
can therefore be set in this dialog. The same option is available in the contrast tool.

![Colormap](./images/cmap.PNG)
*Example with a red blue gradient*

# FFT- Filter
**(Tool → FFT)**

The Fast-Fourier-Transform (FFT) tool allows the user to enhance features of selected
spatial scales from the image. The FFT is an algorithm that transforms from spatial
to frequency domain. When the image is transformed back, the original image is
obtained. By applying a filter to the transformed image, it also gets modified in
the spatial domain. When truncating the power spectrum certain features can be
enhanced. There are three options provided in the FFT tool.
* high-pass: truncates the low-frequency side, filters large spatial structures
* low-pass: truncates the high-frequency side, filters small spatial structures
* bandpass: filters on both sides, selects a certain range
In terms of truncation a filter has to be used. The easiest approach would be an ideal
filter which represents a sharp cutoff. A better approach is a soft filtering method,
such as a Butterworth filter.

![FFT](./images/fft.PNG)
*Example image in spatial domain (left) and frequency domain (right).*

![FFT Filter](./images/fft_filter.PNG)
*Comparison of an ideal filter (left) and a butterworth filter (right), both are high-pass filters.*

![FFT Application](./images/fft_app.PNG)
*FFT-Tool with the filtered example image*

# Wavelet - Filter
**(Tools → Wavelet Filter)**

Similar to the Fourier transformation, the wavelet transform uses a superposition
of functions to represent other functions. In case of the Fourier transformation the
function is superposed in sines and cosines, for the wavelet transformation different
functions are used. Additional an important role in wavelet transformation is the
scale of resolution. The idea is to see both small and gross features at once. This
is done by representing the original signal with a linear combination of the chosen
wavelet function. The resulting coefficients are used for the further analysis.
In terms of choosing a wavelet function, there are multiple options. There are
various wavelet families, each of which contain subclasses with a different number
of coefficients and level of iterations. The choice depends on the case of application.
The solar viewer uses the PyWavelet package, all of the provided wavelet
functions can be selected in the wavelet tool.
An important application of the wavelet transformation is thresholding. The data
is transformed, modified and back-transformed afterwards.
The modification truncates values below a defined threshold, with
this procedure small wavelet coefficients are removed from the representation
which can lead to a noise reduction. In practice rather than eliminating small
wavelet coefficients, the coefficients are reduced depending on the distance from
the threshold (soft thresholding).
The noise level (σ) is initially estimated from the image (Gaussian noise). The wavelet
function can be selected and the thresholding can be applied afterwards.

Before                     | After
:-------------------------:|:-------------------------:|
![](./images/wavelet_before.PNG)  |  ![](./images/wavelet_after.PNG)
*Comparison of an example image, before and after applying the wavelet filter (wavelet:db8, level:3, sigma:4).*

# Derotation
**(Edit → Composite Map → Derotate/Coalign)**

When working with composite maps it could be necessary to compensate the solar
rotation. For larger time differences the rotation should be taken into account.
To remove the supposed movement SunPy offers a derotation function. However
it just rotates linear along the calculated latitude of the center of the field of
view and not differential. Therefore this should only be used for small spatial extends
or short time ranges (see [SunPy documentation](http://docs.sunpy.org/en/v0.9.0/guide/data_types/maps.html#compensating-for-solar-rotation-in-mapcubes)).
Another approach to match features is by coaligning the maps. This is useful when
observing certain features. A feature at the center of the first image will be taken as
reference and the other maps of the map cube are matched to this image (see [SunPy documentation](http://docs.sunpy.org/en/v0.9.0/guide/data_types/maps.html#coalignment-of-mapcubes)).