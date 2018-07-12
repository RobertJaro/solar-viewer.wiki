This section goes one step further by enabling new data models and viewer types. To get
started consider the MVC-pattern discussed [here](./Application-Architecture#basic-application-architecture). 
To create a new viewer controller three components are required:

1. **Controller**: provides the primary interface to the application
2. **View**: is responsible for rendering the data in the application
3. **Model**: stores the data and the visualization settings, it is the foundation for
all content related components

The model has in principle no requirements, the only field is the path which is used
for saving the model to a file. Anyway it should be used as base class for identification
purposes.
The view (Viewer) is a subtype of QWidget and can therefore be added everywhere
in the application. This is the most abstract form of implementation. When specifying
to Matplotlib there is already a viewer implementation which can be used as
base class, it embeds the Matplotlib window and features a loading indicator.
The core piece is the controller. Similar to the components there is a configuration
for the viewer controller available.

* **menu_path**: path to the item in the menu bar, separated by "/"
* **multi_file**: set to True if the viewer consists of multiple files (e.g., composite
map)
* **file_types**: dictionary1 with a string key and a list of extensions as value (e.g.,
{"FITS": ["fits", "fit", "fts"]})

![Viewer Controller](./images/viewer_ctrl.PNG)

```python
from solarviewer.config.base import *


class DemoModel(DataModel):
    def __init__(self):
        # initialization of data
        pass


class DemoView(Viewer):

    def updateModel(self, model: DataModel):
        # refresh content according to the model
        pass


class DemoViewerController(ViewerController):

    def __init__(self, model):
        # classmethods will setup the controller

        self._model = model
        self._view = DemoView()  # create view
        ViewerController.__init__(self)

    @classmethod
    def fromFile(cls, file) -> 'ViewerController':
        # load data from file and create model
        model = DemoModel()
        # create viewer controller
        return cls(model)

    @classmethod
    def fromModel(cls, model: DataModel) -> 'ViewerController':
        # create viewer controller from existing model
        return cls(model)

    def viewer_config(self) -> ViewerConfig:
        return ViewerConfig().setMenuPath("File/Demo")

    @property
    def model(self) -> DataModel:
        # return the model for distribution
        return self._model

    @property
    def view(self) -> Viewer:
        # return the view for adding it in the application
        return self._view

    def updateModel(self, model):
        # set new model for controller and view
        self._model = model
        self._view.updateModel(model)

    def getTitle(self) -> str:
        # generate title or return static value
        return "STATIC"

    @property
    def data_type(self) -> str:
        # return the data identifier
        # for plugins use custom strings: return "DemoData"
        return DataType.SERIES

    @property
    def viewer_type(self) -> str:
        # return the viewer identifier
        # for plugins use custom strings: return "DemoView"
        return ViewerType.MPL
```