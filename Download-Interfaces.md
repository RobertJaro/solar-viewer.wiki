The solar viewer uses the connection to the VSO and HEK provided by SunPy. The
upcoming sections contain a guide on how to use the input interfaces provided by
the solar viewer.
In the application you will also notice the menu item "Data Manager". This is a tool
to access the acquired data. It enables the user to easier access and manage the data
than keeping track of it in the file system.

# Virtual Solar Observatory
**(File → Download Data)**

The first step is to query for entries. Various filters can be applied, but at least the time
and one other filter parameter have to be specified. Filters can be added through the
drop-box at the top. Each new filter is "and" concatenated with the others. Within the
same filter parameter "or" concatenations can be specified additionally. For instance
consider to search for data from the instruments AIA and HMI at a specific time
range. This can be achieved easily by adding the instrument filter and click the plus
sign to add an additional parameter.

The possible filter options are:
* Time Range (in UTC time)
* Instrument
* Source
* Provider
* Wavelength (as range or as specific value)
* Physical Observable

![VSO Download Interface](./images/vso.PNG)

When the query is started a new window will pop up, pending for a result. All
found entries will be listed in this section. The displayed parameters can be configured
by right clicking the title bar.
The desired data can be downloaded through the button at the bottom right, or by
double clicking the entry. Already downloaded data will be opened at this actions.

![Query Results](./images/download_result.PNG)

# Heliophysics Events Knowledgebase
**(File → Download from HEK)**

The heliophysics events knowledgebase is quite similar to the VSO interface.
For the query a time range and the event type have to be specified.
By clicking the search button the known detections are displayed in the box below.
The events of interest can be selected from the list, by pressing the button at the
bottom or double clicking an item a VSO query will be started. The query corresponds
to the parameters of the selected event. Note that it might be possible that
no data can be found for some events. The new results open analogous to the VSO
results.


![HEK Interface](./images/hek.PNG)