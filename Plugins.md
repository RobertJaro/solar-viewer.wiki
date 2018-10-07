The controller is the primary class. By creating subclasses of
this type new functionalities can be added to the application. For the common
use cases the application offers a dynamic set of components which can be used to
implement new features in the existing environment. The specializations are
summarized in their class structure:

![Controller Components](./images/controller_components.PNG)
*Class diagram of the basic controller implementations.*
 
When creating a subclass of one of these classes,
it is automatically initialized and added to the application. There are various options
on how these tools are added to the application (e.g., menu item title, window title,
shortcut), therefore each controller has to provide a configuration parameter which
contains this information. Most of the functionalities are operated through the base
class (e.g., open/close, handle data changes). In this way new functions can be developed
independent of each other. The table below contains a brief summary of the
configuration parameters and the required functions to implement.
In the upcoming subsections these classes are going to be discussed in more detail.

Controller | Configuration | Implementation
--- | --- | ---
Action | menu_path<br>supported_data_types<br>supported_viewer_types<br>shortcut | onAction()
DataAction | inherits from Action | modifyData(data_model)
Dialog | menu_path<br>title<br>supported_data_types<br>supported_viewer_types<br>shortcut | setupContent(content_widget)<br>onDataChanged(viewer_ctrl)<br>modifyData(data_model)
Tool | menu_path<br>title<br>supported_data_types<br>supported_viewer_types<br>orientation<br>shortcut | view()
ViewerTool | inherits from Tool | setupContent(content_widget)<br>connect(viewer_ctrl)<br>disconnect(viewer_ctrl)
DataTool | inherits from Tool | setupContent(content_widget)<br>onDataChanged(viewer_ctrl)<br>modifyData(data_model)
Toolbar | menu_path<br>supported_data_types<br>supported_viewer_types | setup(toolbar_widget)<br>connect(viewer_ctrl)<br>disconnect(viewer_ctrl)

*Overview of controller implementations, with the configuration parameters and the methods required to implement.*

All configuration options are optional. The setup of the returned object is done by
method chaining. The menu path and the supported type properties are configurable
for all of the controller implementations. The **menu_path** defines the position
in the menu bar, by leaving this parameter blank the component will not be accessible
by an direct user selection (e.g., download tool response). The path is separated
by forward slashes ("/"), for example consider the derotation action where the path
is "Edit/Composite Map/Derotate". Existing menus are conserved, the same is true
for menu items, thus for core controllers the menu can be build in advance.
The **supported types** parameter restricts the data which is passed to the component.
These types are related to the currently viewed data in the main frame, when the
component does not support the active data the window will be disabled (i.e., tools,
tool bar) or the action will be disabled in the menu bar (i.e., actions, dialog). Despite
defining the specific supported types there is the option to use ANY instead,
which enables the component for all viewer- and/or data-types. By leaving the supported_viewer_types
parameter empty, it will be assumed that the component does
not depend on any content and is therefore always enabled (e.g., Download Tool).

![Item Configuration](./images/item_config.PNG)

*Field and method overview of the menu item configuration.*

# PyQt

To work efficiently with the provided environment, the Qt-Designer should be used.
With this program the interface can be designed easily. In the Solar Viewer Application
these files can be compiled into py files using ``solarviewer/resource/ui_builder.py``.
Simply place the ui file in the resource folder and execute the ui_builder. The 
corresponding py files can be found in ``solarviewer/ui``.

The result can be used to setup the associated Qt widget (view).
```python
...
view = QWidget()
ui = Ui_Demo() # setup class from Qt-Desginer
ui.setupUi(view)
...
```
Afterwards ui can be used to access the components of the view directly.


When the controller implementations are used with the UI setup the 
plugin corresponds to the view and control separation as specified by the 
MVC pattern.
For more complex features it is convenient to introduce a model. 

# Action Controller

The characteristic of the action controller is that it executes a single action after
the corresponding menu item was clicked (method onAction). The base class
ActionController is not associated with data. An example is the data base settings
functionality, here a dialog is opened and the settings can be changed. Note that a
dialog controller would not work for this task because it is content related.
The subclass **DataActionController** enables access to the currently viewed data.
When using it, the modifyData method has to be implemented. The active data
model is handed over and can be manipulated, the returned object is the modified
data model, the update triggers automatically (redraw viewer, update history,
trigger other components).

```python
from solarviewer.config.base import *

class DemoActionController(ActionController):
    @property
    def item_config(self) -> ItemConfig:
        # configuration by method chaining
        return ItemConfig().setMenuPath("File/Demo")

    def onAction(self):
        # execute action
        pass
```

```python
from solarviewer.config.impl import DataActionController
from solarviewer.config.base import *

class DemoDataActionController(DataActionController):
    @property
    def item_config(self) -> ItemConfig:
        # configuration by method chaining
        return ItemConfig() \
            .setMenuPath("File/Demo") \
            .addSupportedViewer(ViewerType.ANY) \
            .addSupportedData(DataType.MAP)
        
    def modifyData(self, data_model: DataModel) -> DataModel:
        # perform content related action
        return data_model
```

# Dialog Controller

The dialog controller adds an user interface to the action. The setupContent method 
allows to design the content of the dialog, an empty widget can be modified and filled 
during this process. The currently viewed data can be loaded in the onDataChanged 
method. On affirmation the onDataChanged method is executed, which is executed similar 
to the DataActionController. The implementation of the cancel action is optional.

```python
from solarviewer.config.base import *

class DemoDialogController(DialogController):
    @property
    def item_config(self) -> ItemConfig:
        # configuration by method chaining
        return ItemConfig() \
            .setMenuPath("File/Demo") \
            .setTitle("Demo") \
            .addSupportedViewer(ViewerType.ANY) \
            .addSupportedData(DataType.MAP)

    def setupContent(self, content_widget: QWidget):
        # basic ui setup, without any data relation
        # use the ui setup file here 
        # for example Ui_Demo().setupUi(content_widget)
        pass

    def onDataChanged(self, viewer_ctrl: ViewerController):
        # load initial data, do not modify any data here
        # initialize the input values
        # for the model use viewer_ctrl.model
        pass

    def modifyData(self, data_model: DataModel) -> DataModel:
        # manipulate the data here
        return data_model
```

# Tool Controller

The basic tool controller implementation only has to provide any widget through 
the view property. The application takes care about managing this component. 
Additionally it is possible to select the docking region by defining the 
orientation property in the configuration.

```python
class DemoToolController(ToolController):
    @property
    def item_config(self) -> ItemConfig:
        return ItemConfig()  # custom configuration

    @property
    def view(self) -> QWidget:
        pass # return widget
```

More sophisticated options are the data or viewer aware controllers. 
The **DataToolController** is specialized on manipulating the viewed 
data (e.g., contrast tool). Analogues to the dialog controller it provides 
the methods setupContent, onDataChanged and modifyData. 

```python
class DemoDataToolController(DataToolController):
    @property
    def item_config(self) -> ItemConfig:
        return ItemConfig()  # custom configuration

    def setupContent(self, content_widget: QWidget):
        # basic ui setup, without any data relation (use ui setup file)
        pass

    def onDataChanged(self, viewer_ctrl: ViewerController):
        # load data into view
        # triggered on selection change of the viewer
        # unsupported viewer controllers do not have to be considered
        pass

    def modifyData(self, data_model: DataModel) -> DataModel:
        # manipulate the data model
        # triggered on apply
        return data_model
```

The **ViewerToolController** is designed for operations 
on the visualization (e.g., profile tool). In this implementation 
the controller will be notified when the active viewer controller changes. 
The manipulation and cleanup of the view is done by the methods connect and disconnect.

```python
class DemoViewerToolController(ViewerToolController):
    @property
    def item_config(self) -> ItemConfig:
        return ItemConfig()  # custom configuration

    def setupContent(self, content_widget):
        # basic ui setup, without any data relation
        pass

    def connect(self, viewer_ctrl: ViewerController):
        # start manipulating the viewer controller
        # e.g. add a cursor to the view
        pass

    def disconnect(self, viewer_ctrl: ViewerController):
        # stop manipulation of the viewer controller
        # disconnect all events
        pass
```

# Toolbar Controller

The tool bar will be presented as bar with single action items. The ToolbarController manages the 
state of the toolbar (enabled/disabled). The triggered actions in the toolbar have to be handled.
For actions related to the view (such as the ViewerToolController) the ConnectionController can be used.
Data related actions can use the ContentController to access the current data.

```python
class DemoToolbarController(ToolbarController):
    @property
    def item_config(self) -> ItemConfig:
        return ItemConfig()  # custom configuration

    def setup(self, toolbar_widget: QtWidgets.QToolBar):
        # add actions to the toolbar
        # toolbar_widget.addAction("TEXT")
        pass

    def onClose(self):
        # cleanup (e.g. remove all open connections)
        pass
```


# Creating Plugins

New plugins can be added in form of tools, dialogs, actions, tool bars and viewers.
The easiest way to introduce new functionalities is by adding them to the application.
Therefore the project contains the corresponding five Python sub-packages.
When adding a new Python module (.py file) to one of this packages, it will be automatically
recognized during startup. Note that including the new module to the
package also means adding an entry to the __init__.py file (add to __all__ list).
When creating custom plugins they might be to specific for the solar viewer project.
In this case it is possible to create separate Python packages and register them as
a plugin. This can be accomplished by installing the Python package and defining
the plugin as entry point, the unique identifier for solar viewer plugins is "**solarviewer.plugins**".
The configuration for the entry points is in the setup file.

For an example assume we want to register a module "demo_plugin" which is in the
package alongside with the setup file. By using the lines below the plugin will be
available in the solar viewer (after installing "demo_plugin").

```python
from setuptools import setup

setup(
    name='demo_plugin',
    version='1.0',
    py_modules=["demo_plugin"],
    entry_points={"solarviewer.plugins": 'dp=demo_plugin'}
)
```

The static string can be avoided by using the defined field in the solar viewer (use
import "from solarviewer import ENTRY_POINT_PLUGIN_NAME").