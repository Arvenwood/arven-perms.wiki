## User Commands
This page lists all commands related to managing users.

#

#### `/ap users list`
##### Lists all users. Requires permission: `ap.user.list`

#

#### `/ap user <name> create`
##### Creates a user with the given name. Requires permission: `ap.user.create`

#

#### `/ap user <user> delete`
##### Deletes the given user. Requires permission: `ap.user.delete`

#

#### `/ap user <user> info`
##### Provides information about the given user. Requires permission: `ap.user.info`

#

#### `/ap user <user> parents clear`
##### Removes all of the given user's parents. Requires permission: `ap.user.parent.clear`

#

#### `/ap user <user> parents list`
##### Lists all of the given user's parents. Requires permission: `ap.user.parent.list`

#

#### `/ap user <user> parent <group> add`
##### Adds the given group as a parent to the given user. Requires permission: `ap.user.parent.add`

#

#### `/ap user <user> parent <group> remove`
##### Removes the given group as a parent to the given user. Requires permisison: `ap.user.parent.remove`

#

#### `/ap user <user> permissions clear`
##### Clears the given user's permissions. Requires permission: `ap.user.permission.clear`

#

#### `/ap user <user> permissions list`
##### Lists the given user's permissions. Requires permission: `ap.user.permission.list`

#

#### `/ap user <user> permission <permission> check`
##### Checks if the given user has the given permission. Requires permission: `ap.user.permission.check`

#

#### `/ap user <user> permission <permission> define [value=true]`
##### Adds the given permission to the given user. Requires permission: `ap.user.permission.define`

#

#### `/ap user <user> permission <permission> undefine`
##### Removes the given permission from the given user. Requires permission: `ap.user.permission.undefine`

#

#### `/ap user <user> options clear`
##### Clears the given user's options. Requires permission: `ap.user.option.clear`

#

#### `/ap user <user> options list`
##### Lists the given user's options. Requires permission: `ap.user.option.list`

#

#### `/ap user <user> option <key> check`
##### Checks if the given user has the given option. Requires permission: `ap.user.option.check`

#

#### `/ap user <user> option <key> define <value>`
##### Adds the given option to the given user. Requires permission: `ap.user.option.define`

#

#### `/ap user <user> option <key> undefine`
##### Removes the given option from the given user. Requires permission: `ap.user.option.undefine`