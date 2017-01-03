Commits should be atomic. If three separate issues are being fixed (unless they are all fixed by one change), they need to be done as three separate commits. This also applies to whitespace changes, which should be done in their own commit. Whitespace commits should not include code or content changes. Accordingly, code change commits should not include whitespace changes (unless the whitespace changes are on the same lines as the code being changed).
Commit messages should describe what changed, and reference the issue number if the commit closes or is associated with a particular issue. Commit messages should look like this:

```Shell
Feature: Short Description

Optional Long Description
 
Fixes #xxx
Closes #yyy
Ref #zzz
```

Every commit must have a subject (the first line). Everything else is optional.


## Subject
This is the first line. It consists of a feature, like "filterExplorer" or "debug". This line must be 72 characters or less. There should be no full stop (period) at the end.

## Long description
There is a line break between the subject and the long description. The description can have any length and formatting, like lists, but it must be hard-wrapped at 80 characters.

## References
There is a line break between the subject or description and the references, each one on their own line.
Use Fixes when the commit fixes an open issue.
Use Closes when the commit closes an open pull request.
Use Ref when referencing an issue or pull request that is already closed or should remain open. Examples include partial fixes and commits that add a test but not a fix.