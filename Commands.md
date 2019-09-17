Here is a list of commands that the server will handle:

* `/project add <projectname>` - Adds a new project identified by `<projectname>`.

* `/project remove <projectname>` - Removes a project identified by `<projectname>`.

* `/check in <projectname>` - Checks in the user and sets `<projectname>` as the active project. If no `<projectname>` is specified, the active project will be logged as "other".

* `/check out` - Checks out the user and sets any active project to inactive.

* `/time <projectname>` - shows how much time you have spent on a project specified by `<projectname>`, if no project is specified, it shows how much time you have spent in the current session.

* `/active` - shows the current active project.

### Teams

* `/team add <teamname>` - Creates a new team identified by `<teamname>`.

* `/team remove <teamname>` - Removes a team identified by `<teamname>`.

* `/team addmember <teamname> <username>` - Adds a member identified by `<username>` to the team identified by `<teamname>`.

* `/team removemember <teamname> <username>` - Removes a member identified by `<username>` from the team identified by `<teamname>`.