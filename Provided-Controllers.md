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

