# Components

The application consists on a plugin structure. Every feature is a plugin interacting 
with the core application and other plugins. The type of plugin is deciding for the 
functionality in the application. The available types are:

1. Tools (e.g., profile, data highlighting)
2. Dialogs (e.g., colormap, norm)
3. Actions (e.g., derotation, crop)
4. Toolbar
5. Viewers (e.g., map, time series)

**Tools** are dockable windows which stay open during the use of the application. The
**action** has not necessarily a visualization, it executes a single time. The **dialogs** are
opened modal in the application (a choice has to be made before the application can
be used again). **Toolbars** stay open during the use of the application, in contrast to
the tools, they are strictly related to the viewers and have a different representation.
**Viewers** are opened in the central content tabs section, they form the core piece
of the application.

# Basic Application Architecture

The application uses two important design patterns which grant an easy to use
project structure. The first and most important pattern is the Model-ViewController
(MVC) pattern which is commonly used in applications which rely on a
graphical-user-interface (GUI). The primary intention is the separations of concerns.
Basically the pattern splits up the application into three parts. The responsibilities
of these parts can be defined quite different depending on the specific use case. For
this application the roles are defined as followed:

* **Model**: Holds the data and executes basic data manipulation
* **View**: Representation of the data according to the model
* **Controller**: Receives input from the view and manipulates it. Changes the data
in the model.

![Model-View-Controller Pattern](./images/mvc.PNG)

The primary component is the controller which is responsible for all interactions and
actions on the model, it provides the view to other controllers and also updates the
view according to the model. For this design the model just contains the data and
provides basic data manipulation options. The view is the layer of representation,
the user interactions will be redirected to the controller.

The second pattern is the Inversion of Control (IoC). The intention is to remove
dependencies from the code and to store single instances, rather than
instantiating new objects every time. For the solar viewer application it is used to
automatically detect controllers, instantiate them and provide them throughout the
application.

This registration process is done by scanning the application for subclasses of
the controller class (solarviewer.config.base.Controller). All operations in the
application are provided by controllers which get loaded during startup. These
controllers will be instantiated and stored in the IoC-container and can in return be
requested by any other component in the application. In this way the dependencies
get injected rather than created by the component itself.

The use will become clear by combining these two patterns. When the application
is started every subclass of controller will be loaded, the communication
between the different tools/dialogs/actions/viewers and the application is all
handled by their controllers. Therefore the model and the view are held by the
controller and can be accessed through it. The controllers are linked with each other
by the IoC.

# Data Types

The primary data type is the DataModel associated with the viewer controller. To
distinguish between different data and viewer types these attributes are assignable
to the corresponding viewer controller (see [plugins](./Plugins)). This assignment
is used to check compatibilities with the other components (e.g., actions, tools).
The types have to be unique strings, there is an existing list of types which can be
used when creating new components.

In principle these keys can be chosen freely for distinguishing purposes, but it is
advised to stick to the naming conventions. To make things clear, consider this example:
The SunPy map viewer has the data type "SunPy Map" and the viewer type
"MPL", the time series viewer has the data type "SunPy Series" and also the viewer
type "MPL". When using the default tool bar it can be used for both viewers, therefore
it supports any data type and only limits it functionality to "MPL". If the viewer
types would have been chosen differently (e.g., "MapViewer") this connection would
not be possible.
For the core application (without external plugins) there are enum types available. 
Despite the defined types there are two additional
options NONE(="") and ANY(="any").

![Data Types](./images/types.PNG)