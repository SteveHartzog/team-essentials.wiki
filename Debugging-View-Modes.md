### **Debugging Viewmodes**
#### onDebugStart
When you start a debugging session, by default the debug view and console are shown, however this is configurable with any explorer or output windows in the team.config `debug` section. Allowed properties include any of the VS Code commands (see the default keyboard bindings for the full list). Additionally, if you have a preLaunchTask set in your launch.json - you can have that task (usually a watcher) terminiated when you press `shift-f5` by setting `terminatePreLaunchTask` property on `stop`.
> **NOTE**: You must use the `shift+f5` for `stop` settings to work.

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
