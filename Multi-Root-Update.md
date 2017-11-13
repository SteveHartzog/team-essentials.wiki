## What\'s new for the multi-root update for VS Code v1.18+ <small><font style="color:grey">[2017.11.13]</font></small>:
What is multi-root? Basically, you can now open multiple folders (each with it's own `.vscode` settings folder) and they will all show under their own roots in the explorer pane. Additionally there is a new multi-root config file `{name}.code-workspace` file for all multi-root settings (that apply across all workspace folders in the project.

Here is what has been added or changed in Team Essentials to support multi-root workspaces:
 - **<font style="color:limegreen">[New]</font> Configuration Wizard**: Need a little help with configuration? The new wizard can be launched from the Team Essentials Welcome message or by going to F1 > `Team Essentials: Configuration Wizard` at any time. It will handle New users as well as help existing users upgrade to the current configuration files (for one or multiple workspaces). Additionally it will `insert` the appropriate lines into your `.gitignore` for you (so you can review and save the changes).
 - **<font style="color:limegreen">[New]</font> Welcome Message**: Now with every release you will be presented a Welcome Message with multiple choices:
   1. View the Release Notes: See the latest changes or hide this message forever. Your choice. If you simply close it, it will not return until a new version is released.
   2. Run Configuration Wizard.
   3. Never Show Again: Exactly what it says. You will not be bothered again.
   - Finally, you can also disable the welcome message manually in your global user settings:
     ```javascript
     // On windows: `~/AppData/Roaming/Code/User/settings.json`
     "teamEssentials.disableWelcome": true
     ```
 - **<font style="color:limegreen">[New]</font> Feature Opt-in**: For new users, all features will be disabled until you run the Configuration Wizard or manually add the configuration (see the documentation). You won\'t even see the statusbar if the workspace folder has no filters configured.
 - **<font style="color:limegreen">[New]</font> Statusbar Rewritten**:
   - The filter selection has also been updated to show the current workspace folder (or not if in a single workspace setup).
   - You can now customize the statusbar configuration. These settings should be placed in either the new multi-root config `{name}.vscode-workspace` or, the user\'s global settings file (which varies by platform)):
     ```javascript
      "settings": {
        // Change statusbar location
        "teamEssentials.statusbar.align": "left",

        // If you have a left aligned icon and you want it to go farther left, just set a positive priority. i.e. to be in front of the git branch status on the left it must be at least 10000.
        "teamEssentials.statusbar.priority": 10000,

        // Statusbar getting too busy? You can now hide Team Essentials from the statusbar.
        "teamEssentials.statusbar.disable": true,

        // The statusbar icon has changed from "repo" to "search" in this update (because it makes more sense), but if you don't like it you can now choose your own from octicons @ https://octicons.github.com/. How about an eye?
        "teamEssentials.statusbar.icon": "eye",

        // Or you can hide the icon completely!
        "teamEssentials.statusbar.hideIcon": true
      }
      ```
 - **<font style="color:limegreen">[New]</font> Required Team Extensions** are now directly in your `.vscode/extensions.json`, under the `required` key.
 - **<font style="color:limegreen">[New]</font> Configuration Schemas**: Need a little help when manually configuring all the settings files?
   - Team Settings schema (for `team-essentials/settings.json`).
   - Debug Settings schema (for `team-essentials/debug.json`).
   - Extensions schema (for `.vscode/extensions.json`) now extended to include 'required' extensions.
 - **<font style="color:limegreen">[New]</font> Global Debug Settings**: In additional to regular debug settings per workspace folder you can now add your debug settings to the new multi-root configuration file `{name}.vscode-workspace` with the full configuration name:
   ```javascript
   "settings": {
      // Change what is shown in the output window on debug start.
      "teamEssentials.debug.start.output": "workbench.debug.action.focusRepl",

      // Change what is shown in the explorer window on debug start.
      "teamEssentials.debug.start.explorer": "workbench.view.debug",

      // Change what is shown in the output window on debug stop.
      "teamEssentials.debug.stop.output": "workbench.action.output.toggleOutput",

      // Change what is shown in the explorer window on debug stop.
      "teamEssentials.debug.stop.explorer": "workbench.view.explorer",

      // Change what is shown in the explorer window on debug stop.
      "teamEssentials.debug.stop.terminatePreLaunchTask": true
   }
   ```
 - **<font style="color:dodgerblue">[Changed]</font> Shell Changes without any additional steps**: The Change Shell feature now kills and restarts your terminal for you - and poof, new shell. Also, this feature will _only_ show on VS Code for windows. [<small>I am open to pull requests for changing the shell on Mac/Linux</small>]
 - **<font style="color:dodgerblue">[Changed]</font> Team Settings** (previously called "Defaults"): With the new settings key in the multi-root workspace file `{name}.vscode-workspace`, your global team settings in multi-root are solved. In single-root workspaces you now place all of your team settings in `.vscode/team-essentials/settings.json` with full schema/autocompletion support for all settings.