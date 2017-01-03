### User Settings
#### `.vscode/user.json`
   - `terminal`: This sets the users' default shell and will be applied every time the project is loaded.
   - `extensions.required.installed`: This confirms that the required extensions have been installed.
   - `explorer.filter`: This sets the users filter that will be applied every time the project is loaded.


### Team Settings
#### `.vscode/team.json`
Place your teams' settings here. Team Essentials adds intellisense to make this easy.
   - `defaults`: Put all of your default workspace settings (editor.tabSize, stylelint.enable, etc).
   - `explorer.filters`: Put your custom workspace filters in named groups. A `default` group must be created that will be applied with each filter except for the `admin` filter. You must have at least `default`, `admin` and one other group.
   - `extensions.required`: An array of strings representing the extensions that **must** be installed with your projects in the "publisher.project" fromat (e.g. "msjsdiag.debugger-for-chrome").
   - `debug`: You can define your debug `start` and `stop` views for both the output and explorer panes. Additionally you can terminate your preLaunchTask when using the `shift+f5` keybinding.
   - example json:

     ```javascript
     {
       "explorer.filters": {
         "default": {
           // Config files
           ".vscode": true,
           ".gitignore": true,
           ".stylelintrc": true,
           "config.js": true,
           "karma.conf.js": true,
           "tsconfig.json": true,
           "tslint.json": true,
           "test/aurelia-karma.js": true,
           "test/unit/setup.ts": true,
           // Build files
           "output": true,
           "custom_typings": true,
           "tools": true,
           "package.json": true,
           "LICENSE": true,
           "README.md": true,
         "client": {
           "server": true,
           "client/environment.*": true,
           "client/**/*.js": {
            "when": "$(basename).ts"
           },
           "client/**/*.map": true
         },
         "server": {
           "client": true,
           "scripts": true,
           "images": true,
           "server/index.js": true,
           "server/index.js.map": true,
           "server/**/*.js": {
             "when": "$(basename).ts"
           },
           "server/**/*.map": true
         },
         "admin": {
           "server/index.js": true,
           "server/index.js.map": true,
           "server/**/*.js": {
             "when": "$(basename).ts"
           },
           "server/**/*.map": true,
           "client/**/*.js": {
             "when": "$(basename).ts"
           },
           "client/**/*.map": true
         }
       },
       "extensions.required": [
         // Debuggers
         "msjsdiag.debugger-for-chrome",
         "msjsdiag.debugger-for-edge",
         // linters
         "eg2.tslint",
         "shinnn.stylelint",
         // Intellisense
         "christian-kohler.npm-intellisense",
         "JerryHong.autofilename",
         "mrmlnc.vscode-scss",
         "IBM.output-colorizer"
       ],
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
     ```