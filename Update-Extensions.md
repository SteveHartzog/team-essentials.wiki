### **Update Extensions**
#### `teamEssentials.updateExtensions`
You can define a list of required Team extensions directly inside VS Code's `.vscode/extensions.json` that must be installed. These extensions are installed the first time the project is loaded with Team Essentials (after running the configuration wizard and committing). You can also run it manually and choose Required, Recommended or All.
```JavaScript
{
. "required": [
.   'eamodio.gitlens',
.   'msjsdiag.debugger-for-edge',
.   'joelday.docthis'
  ],
. "recommendations": [
.   'AureliaEffect.aurelia',
.   'IBM.output-colorizer',
.   'PKief.material-icon-theme'
. ]
}
```

[[https://github.com/SteveHartzog/team-essentials/blob/master/images/required-extensions.gif|alt=Required Extensions]]
