#### debugStart
When you start a debugging session, you can assign the debug view and console to be shown (as shown below), however this is configurable with any explorer or output windows in the `.vscode/team-essentials/debug.json`. Allowed properties include any of the VS Code commands (see the default keyboard bindings for the full list). 

#### debugStop (`shift-F5` is automatically bound)
To stop a debug session, simply press `shift-F5` and your views will be changed back to the explorer and hide the output window (as shown below). Additionally, if you have a preLaunchTask set in your launch.json - you can have that task (usually a watcher) terminated when you press `shift-F5` by setting `terminatePreLaunchTask` property on `stop` (as shown in the example below).

```json
{
  "debug": {
    "start": {
      "output": "workbench.debug.action.focusRepl",
      "explorer": "workbench.view.debug"
    },
    "stop": {
      "output": "workbench.action.output.toggleOutput",
      "explorer": "workbench.view.explorer",
      "terminatePreLaunchTask": true
    }
  }
}
