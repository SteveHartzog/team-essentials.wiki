You can now customize the statusbar configuration. These settings should be placed in either the new multi-root config `{name}.vscode-workspace` or, the user\'s global settings file (which varies by platform)):
```javascript
"settings": {
  // Change statusbar location
  "teamEssentials.statusbar.align": "left",

  // If you have a left aligned icon and you want it to go farther left, just set a positive priority.
  // i.e. to be in front of the git branch status on the left it must be at least 10000.
  "teamEssentials.statusbar.priority": 10000,

  // Statusbar getting too busy? You can now hide Team Essentials from the statusbar.
  "teamEssentials.statusbar.disable": true,

  // The statusbar icon has changed from "repo" to "search" in this update (because it makes more sense), 
  // but if you don't like it you can now choose your own from octicons @ https://octicons.github.com/.
  "teamEssentials.statusbar.icon": "eye",

  // Or you can hide the icon completely!
  "teamEssentials.statusbar.hideIcon": true
}
```
