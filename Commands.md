Here is a list of commands that the server will handle:

* `/rf-help` - Wiews a list of all commands.

### Project

* `/rf-projectadd <projectname>` - Adds a new project identified by `<projectname>`.

* `/rf-projectremove <projectname>` - Removes a project identified by `<projectname>`.

### Check in / Check out

* `/rf-checkin <projectname>` - Checks in the user and sets `<projectname>` as the active project. If no `<projectname>` is specified, the active project will be logged as "other".

* `/rf-checkout` - Checks out the user and sets any active project to inactive.

* `/rf-checktime <projectname>` - shows how much time you have spent on a project specified by `<projectname>`, if no project is specified, it shows how much time you have spent in the current session.

* `/rf-checkactive` - shows the current active project.

### Teams

* `/rf-teamadd <teamname>` - Creates a new team identified by `<teamname>`.

* `/rf-teamremove <teamname>` - Removes a team identified by `<teamname>`.

* `/rf-teamaddmember <teamname> <username>` - Adds a member identified by `<username>` to the team identified by `<teamname>`.

* `/rf-teamremovemember <teamname> <username>` - Removes a member identified by `<username>` from the team identified by `<teamname>`.