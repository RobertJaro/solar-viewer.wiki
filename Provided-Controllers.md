An important part is the information transfer in the application. 
The communication is handled through the controllers, to access another 
controller it can be requested from the [IoC-Container](./Application-Architecture#basic-application-architecture). 
The other option is to request a list of matching controllers, 
both methods are presented in the code block below. The key is the controller name. 
When requesting it either the name parameter can be used 
(as done in the example below) or the string can be defined directly. 
An overview of the core controllers and 
their callable methods is presented in the table below. 

```python
from solarviewer.config.ioc import *

class DemoController(Controller):
    content_ctrl = RequiredFeature(ContentController.name)
    tool_ctrls = MatchingFeatures(IsInstanceOf(ToolController))
```

Controller | Provided Methods
--- | ---
ContentController | getViewerController(v_id: int) → ViewerController<br>getDataModel(v_id: int) → DataModel<br>getCurrentId() → int<br>subscribeViewerAdded(action: Callable) → int<br>subscribeViewerClosed(action:Callable) → int<br>subscribeDataChanged(v_id: int, action: Callable) → int<br>addViewerController(ctrl: ViewerController)<br>unsubscribe(sub_id: int)
AppController | openController(controller_name: str)
HistroyController | undo(v_id: int)
StatusBarController  | setText(text: str)
ViewerConnectionController | subscribe(sub: ConnectionMixin) → int<br>unsubscribe(subscription_id: int)<br>add_lock(lock: ViewerLock)<br>remove_lock()<br>

# Utility Functions
Despite the controllers there are utility functions available to perform common tasks (``solarviewer/util.py`` ).

## Threading

In order for the application to remain responsive, it is necessary to use threading. It is important
that the application executes all UI actions in the main thread. For the 
data related [plugins](./Plugins) this is already included in the workflow. For custom implementations 
the util functions can be used:

###### executeWaitTask(event: Event, call_after: Callable, call_after_args=[])
Waits for the event to finish and executes the call after function afterwards.

###### executeTask(execution: Callable, args=[], call_after: Callable = None, call_after_args=[])
Executes the function and executes afterwards the call after function.
The return value of the execution function will be passed to the call_after function as first parameter if not None.

###### executeLongRunningTask(execution: Callable, args=[], message="", call_after: Callable = None, call_after_args=[])
Shows a waiting indicator and executes the function. Afterwards the call after function is called.
The return value of the execution function will be passed to the call_after function as first parameter if not None.

## Installation

The application offers the option to install python packages. This allows
to implement plugins without adding additional dependencies to the application.

###### checkPackages(package_names: List[str]) -> bool
True if the packages are installed, False otherwise.

###### installMissingAndExecute(package_names: List[str], execution: Callable, args=[])
Checks for missing packages. The execution function is called when the requirements are fulfilled or the
missing packages could be installed. If packages are missing the user will be asked if he wants to install
the missing packages, on affirmation the installation task starts.

## UI

Frequently used custom ui components can be found in ``solarviewer/ui/util.py``.

###### NotificationBox(QFrame)
 Message box for tool windows and dialogs. Use ``showMessage(message: str)`` to set the text.
 To hide the Notification box use ``hide()``.
 
###### QColorButton(QPushButton)
Color chooser button. Use ```setColor(color: QColor)``` to change the color selection and ``color() -> QColor``
to get the current selection.