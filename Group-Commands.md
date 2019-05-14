This page lists all commands related to managing groups.

### Index

- `/ap`
  - `groups`
    - [`list`](#ap-groups-list)
  - [`group <name> create`](#ap-group-name-create)
  - `group <group>`
    - [`delete`](#ap-group-group-delete)
    - [`info`](#ap-group-group-info)
    - `options`
      - [`clear`](#ap-group-group-options-clear)
      - [`list`](#ap-group-group-options-list)
    - `option`
      - [`check`](#ap-group-group-option-check)
      - [`define`](#ap-group-group-option-define)
      - [`undefine`](#ap-group-group-option-undefine)
    - `parents`
      - [`clear`](#ap-group-group-parents-clear)
      - [`list`](#ap-group-group-parents-list)
    - `parent <parentGroup>`
      - [`add`](#ap-group-group-parent-parentgroup-add)
      - [`remove`](#ap-group-group-parent-parentgroup-remove)
    - `permissions`
      - [`clear`](#ap-group-group-permissions-clear)
      - [`list`](#ap-group-group-permissions-list)
    - `permission <permission>`
      - [`check`](#ap-group-group-permission-permission-check)
      - [`define`](#ap-group-group-permission-permission-define)
      - [`undefine`](#ap-group-group-permission-permission-undefine)

#

#### `/ap groups list`
##### Lists all groups.
##### Permission: `arven.perms.groups.list`

#

#### `/ap group <name> create`
##### Creates a group with the given name.
##### Permission: `arven.perms.group.create`

#

#### `/ap group <group> delete`
##### Deletes the given group.
##### Permission: `arven.perms.group.delete`

#

#### `/ap group <group> info`
##### Provides information about the given group.
##### Permission: `arven.perms.group.info`

#

#### `/ap group <group> options clear`
##### Clears the given group's options.
##### Permission: `arven.perms.group.option.clear`

#

#### `/ap group <group> options list`
##### Lists the given group's options.
##### Permission: `arven.perms.group.option.list`

#

#### `/ap group <group> option <key> check`
##### Checks if the given group has the given option.
##### Permission: `arven.perms.group.option.check`

#

#### `/ap group <group> option <key> define <value>`
##### Adds the given option to the given group.
##### Permission: `arven.perms.group.option.define`

#

#### `/ap group <group> option <key> undefine`
##### Removes the given option from the given group.
##### Permission: `arven.perms.group.option.undefine`

#

#### `/ap group <group> parents clear`
##### Removes all of the given group's parents.
##### Permission: `arven.perms.group.parent.clear`

#

#### `/ap group <group> parents list`
##### Lists all of the given group's parents.
##### Permission: `arven.perms.group.parent.list`

#

#### `/ap group <group> parent <parentGroup> add`
##### Adds the given parent group as a parent to the given group.
##### Permission: `arven.perms.group.parent.add`

#

#### `/ap group <group> parent <parentGroup> remove`
##### Removes the given parent group as a parent to the given group.
##### Permission: `arven.perms.group.parent.remove`

#

#### `/ap group <group> permissions clear`
##### Clears the given group's permissions.
##### Permission: `arven.perms.group.permission.clear`

#

#### `/ap group <group> permissions list`
##### Lists the given group's permissions.
##### Permission: `arven.perms.group.permission.list`

#

#### `/ap group <group> permission <permission> check`
##### Checks if the given group has the given permission.
##### Permission: `arven.perms.group.permission.check`

#

#### `/ap group <group> permission <permission> define [<value>=true]`
##### Adds the given permission to the given group.
##### Permission: `arven.perms.group.permission.define`

#

#### `/ap group <group> permission <permission> undefine`
##### Removes the given permission from the given group.
##### Permission: `arven.perms.group.permission.undefine`