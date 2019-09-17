Here is a list of commands that the server will handle:

* `/addproject <projectname>` - Adds a new project identified by `<projectname>`.

* `/checkin <projectname>` - Checks in the user and sets `<projectname>` as the active project. If no `<projectname>` is specified, the active project will be logged as "other".

* `/checkout` - Checks out the user and sets any active project to inactive.

* `/addteam <teamname>` - Creates a new team identified by `<teamname>`.

* `/addmember <teamname> <username>` - Adds a member identified by `<username>` to the team identified by `<teamname>`.

* `/time <projectname>` - shows how much time you have spent on a project specified by `<projectname>`, if no project is specified, it shows how much time you have spent in the current session.

* `/active` - shows the current active project.