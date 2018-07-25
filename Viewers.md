The current version covers multiple data visualization methods. The primary method
for viewing solar data is through the SunPy functionalities using Matplotlib. An overview
can be found in the table below. Each viewer provides certain tools, they are only enabled
when the appropriate viewer is shown. The tabs containing the viewer open in the
main content area and are also adjustable within it by dragging them in the desired
position.

Data Type | Viewer Type | Description
--- | --- | ---
SunPy Map | Matplolib | Visualization of 2D solar maps, using coordinates and predefined plot settings according to the instrument specified by SunPy
SunPy Map, 2D FITS | Ginga | 2D scientific data viewer, primarily focused on astrophysical data.
SunPy Composite Map | Matplotlib | Overlaying Map with adjustable visibility of each layer.
SunPy Series | Matplotlib | Visualization of timeseries from various instruments.
Radiospectra | Matplotlib | Uses the [radiospectra](http://docs.sunpy.org/projects/radiospectra/en/latest/) package to visualize spectrograms from [e-Callisto](http://www.e-callisto.org/) instruments.
2D FITS | Matplotlib | Representation through the AstroPy package, including the coordinate system (WCS).

# Data Types

Most tools throughout the application rely on the SunPy data types, therefore this
section gives a short overview of them (for caparison see the [SunPy documentation](http://docs.sunpy.org/en/stable/guide/data_types/index.html)).

The primary visualization method is through the SunPy **Map**. A map is a spatialaware
array, in most cases this will be an image. There are different types of maps,
each of which represents a specific scientific instrument (e.g. AIA, HMI, EIT). Currently
there is support for various instruments from missions such as SOHO, SDO,
Hinode and others, a full list can be found in the SunPy documentation. Unknown
tools will be setup generically, despite this it is possible for developers to add new
map implementations.

**TimeSeries** is another data type which represents the variation of a observation parameter
over time. In the solar viewer application the time series is always created
through an appropriate FITS file, but there are also other options to create the data
and represent it as SunPy time series. In the SunPy documentation you will also
find a list of currently supported instruments such as EVE, LYRA, GOES, RHESSI
and NOAA.

In addition to the SunPy data types, it is generally possible to open any **2D FITS** file
with the viewer application. In this case the data is read with the AstroPy package
and visualized either by Matplotlib (common method for AstroPy) or with Ginga.

# Viewer Types

Basically there are two visualization methods available in the application.
**Ginga** is a FITS-viewer developed at the Subaru Telescope. It provides a
full viewer application, despite this it is also possible to use the viewer in custom
applications as it is done for the solar viewer.
The other viewer type is **Matplotlib**, it is a 2D visualization tool which produces
publication quality figures. It is the primary visualization method used
in SciPy and SunPy and is therefore strongly bound to the solar viewer application.
