Here is a list of commands that the server will handle:

### Project

* `/projectadd <projectname>` - Adds a new project identified by `<projectname>`.

* `/projectremove <projectname>` - Removes a project identified by `<projectname>`.

### Check in / Check out

* `/checkin <projectname>` - Checks in the user and sets `<projectname>` as the active project. If no `<projectname>` is specified, the active project will be logged as "other".

* `/checkout` - Checks out the user and sets any active project to inactive.

* `/checktime <projectname>` - shows how much time you have spent on a project specified by `<projectname>`, if no project is specified, it shows how much time you have spent in the current session.

* `/checkactive` - shows the current active project.

### Teams

* `/teamadd <teamname>` - Creates a new team identified by `<teamname>`.

* `/teamremove <teamname>` - Removes a team identified by `<teamname>`.

* `/teamaddmember <teamname> <username>` - Adds a member identified by `<username>` to the team identified by `<teamname>`.

* `/teamremovemember <teamname> <username>` - Removes a member identified by `<username>` from the team identified by `<teamname>`.