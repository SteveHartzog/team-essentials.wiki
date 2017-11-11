### **Debugging Viewmodes**
#### onDebugStart
When you start a debugging session, you can assign the debug view and console to be shown (as shown in the example below), however this is configurable with any explorer or output windows in the `.vscode/team-essentials/debug.json`. Allowed properties include any of the VS Code commands (see the default keyboard bindings for the full list). Additionally, if you have a preLaunchTask set in your launch.json - you can have that task (usually a watcher) terminated when you press `shift-f5` by setting `terminatePreLaunchTask` property on `stop` (as shown in the example below).
> **NOTE**: `shift+f5` is automatically bound, and you must use it to trigger the `stop` view layout.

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
