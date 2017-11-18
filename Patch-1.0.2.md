## 1.0.2 - Patch (2017-11-17)

This release contains a number of fixes, to include:
- Changing Windows Shell now saves to the correct location in multi-root workspaces (user global)
- An empty config.js was being saved to project roots, my bad.
- Workspace settings were being pulled from the wrong location.

Also, a new `teamEssentials.logLevel` setting has been added. Options include 'errors' (only), 'info' (default) and 'verbose'.