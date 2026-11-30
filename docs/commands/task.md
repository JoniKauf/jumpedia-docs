---
title: Task
description: Commands for interacting with tasks.
sidebar_position: 6
---

import Command, * as C from "@site/src/components/Command";

Commands for creating, managing, and interacting with tasks.

## Basic

### Information

<Command
    command="task info"
    args={[
        {
            name: "task_name_or_alias",
            requirement: C.ArgumentRequirement.Required,
            description: "The name or alias of a task for which to show information.",
        },
        {
            name: "list_name",
            requirement: C.ArgumentRequirement.Optional,
            description: "The name of the list to search the task in. If unspecified, the interacting user's selected list if specified, otherwise the community's default selected list.",
        },
    ]}
    permissions={[]}
>

Shows the specified task's field mapping.

</Command>

<Command
    command="task info_user"
    args={[
        {
            name: "task_name_or_alias",
            requirement: C.ArgumentRequirement.Required,
            description: "The name or alias of a task for which to show information.",
        },
        {
            name: "user",
            requirement: C.ArgumentRequirement.Optional,
            description: "The user whose task-specific user data should be shown. If unspecified, the interacting user.",
        },
        {
            name: "list_name",
            requirement: C.ArgumentRequirement.Optional,
            description: "The name of the list to search the task in. If unspecified, the interacting user's selected list if specified, otherwise the community's default selected list.",
        },
    ]}
    permissions={[]}
>

Shows the specified task's field mapping and additionally the user's user field mapping of the specified task.

</Command>

<Command
    command="tasks browse"
    args={[
        {
            name: "filter_dsl",
            requirement: C.ArgumentRequirement.Optional,
            description: "The filter to apply, specified via the Filter DSL. If unspecified, no filter is applied.",
        },
        {
            name: "sort_dsl",
            requirement: C.ArgumentRequirement.Optional,
            description: "The sort order to apply, specified via the Sort DSL. If unspecified, the tasks are sorted by name.",
        },
        {
            name: "yield_dsl_sequence",
            requirement: C.ArgumentRequirement.Optional,
            description: "The attributes to display, specified via the Sequence DSL. If unspecified, the name and alias attributes will be displayed.",
        },
        {
            name: "list_name",
            requirement: C.ArgumentRequirement.Optional,
            description: "The name of the list to browse. If unspecified, the interacting user's selected list if specified, otherwise the community's default selected list.",
        },
    ]}
    permissions={[]}
>

Shows all tasks' field mappings in the specified list matching the specified filter and sort order.

</Command>

<Command
    command="tasks browse_user"
    args={[
        {
            name: "user",
            requirement: C.ArgumentRequirement.Optional,
            description: "The user whose task-specific user field mappings should be shown. If unspecified, the interacting user.",
        },
        {
            name: "filter_dsl",
            requirement: C.ArgumentRequirement.Optional,
            description: "The filter to apply, specified via the Filter DSL. If unspecified, no filter is applied.",
        },
        {
            name: "sort_dsl",
            requirement: C.ArgumentRequirement.Optional,
            description: "The sort order to apply, specified via the Sort DSL. If unspecified, the tasks are sorted by name.",
        },
        {
            name: "yield_dsl_sequence",
            requirement: C.ArgumentRequirement.Optional,
            description: "The attributes to display, specified via the Sequence DSL. If unspecified, the name, alias and all user attributes will be displayed.",
        },
        {
            name: "list_name",
            requirement: C.ArgumentRequirement.Optional,
            description: "The name of the list to browse. If unspecified, the interacting user's selected list if specified, otherwise the community's default selected list.",
        },
    ]}
    permissions={[]}
>

Shows all field mappings together with the specified user's user field mappings of the tasks the user has obtained in the specified list matching the specified filter and sort order.

</Command>

<Command
    command="tasks browse_missing"
    args={[
        {
            name: "user",
            requirement: C.ArgumentRequirement.Optional,
            description: "The user whose missing tasks should be shown. If unspecified, the interacting user.",
        },
        {
            name: "filter_dsl",
            requirement: C.ArgumentRequirement.Optional,
            description: "The filter to apply, specified via the Filter DSL. If unspecified, no filter is applied.",
        },
        {
            name: "sort_dsl",
            requirement: C.ArgumentRequirement.Optional,
            description: "The sort order to apply, specified via the Sort DSL. If unspecified, the tasks are sorted by name.",
        },
        {
            name: "yield_dsl_sequence",
            requirement: C.ArgumentRequirement.Optional,
            description: "The attributes to display, specified via the Sequence DSL. If unspecified, the name and alias attributes will be displayed.",
        },
        {
            name: "list_name",
            requirement: C.ArgumentRequirement.Optional,
            description: "The name of the list to browse. If unspecified, the interacting user's selected list if specified, otherwise the community's default selected list.",
        },
    ]}
    permissions={[]}
>

Shows all field mappings of tasks that have not yet been given to the specified user in the specified list matching the specified filter and sort order.

</Command>

### Give & Take

<Command
    command="task give"
    args={[
        {
            name: "task_name_or_alias",
            requirement: C.ArgumentRequirement.Required,
            description: "The name or alias of the task to give.",
        },
        {
            name: "user_field_mapping_dsl",
            requirement: C.ArgumentRequirement.Optional,
            description: "The user field mapping to assign, specified via the Mapping DSL. If unspecified, it is considered empty.",
        },
        {
            name: "user",
            requirement: C.ArgumentRequirement.Optional,
            description: "The user to give the task to. If unspecified, the interacting user.",
        },
        {
            name: "list_name",
            requirement: C.ArgumentRequirement.Optional,
            description: "The name of the list to search the task in. If unspecified, the interacting user's selected list if specified, otherwise the community's default selected list.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Moderator",
            description: "Required when giving a task to another user.",
        },
    ]}
>

Gives the specified task to the specified user, marking it as completed. The specified user field mapping is also set.

</Command>

<Command
    command="task take"
    args={[
        {
            name: "task_name_or_alias",
            requirement: C.ArgumentRequirement.Required,
            description: "The name or alias of the task to take.",
        },
        {
            name: "user",
            requirement: C.ArgumentRequirement.Optional,
            description: "The user to take the task from. If unspecified, the interacting user.",
        },
        {
            name: "list_name",
            requirement: C.ArgumentRequirement.Optional,
            description: "The name of the list to search the task in. If unspecified, the interacting user's selected list if specified, otherwise the community's default selected list.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Moderator",
            description: "Required when taking a task from another user.",
        },
    ]}
>

Takes the specified task from the specified user, marking it as not completed. 

The specified user's user field mapping for the specified task is also cleared irreversibly!

</Command>

<Command
    command="task edit given"
    args={[
        {
            name: "task_name_or_alias",
            requirement: C.ArgumentRequirement.Required,
            description: "The name or alias of the task whose user field mapping should be edited.",
        },
        {
            name: "new_user_field_mapping",
            requirement: C.ArgumentRequirement.Required,
            description: "The new user field mapping, specified via the Mapping DSL.",
        },
        {
            name: "edit_mode",
            requirement: C.ArgumentRequirement.Required,
            description: "How the current and new user field mapping are edited together.",
        },
        {
            name: "user",
            requirement: C.ArgumentRequirement.Optional,
            description: "The user whose task should be edited. If unspecified, the interacting user.",
        },
        {
            name: "list_name",
            requirement: C.ArgumentRequirement.Optional,
            description: "The name of the list to search the task in. If unspecified, the interacting user's selected list if specified, otherwise the community's default selected list.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Moderator",
            description: "Required when editing another user's task.",
        },
    ]}
>

Edits the user field mapping of the specified task for the specified user according to the selected edit mode.

</Command>


## Privileged

### Creation & Deletion

<Command
    command="task create"
    args={[
        {
            name: "task_name",
            requirement: C.ArgumentRequirement.Required,
            description: "The name of the task to create.",
        },
        {
            name: "list_name",
            requirement: C.ArgumentRequirement.Required,
            description: "The name of the list to create the task in.",
        },
        {
            name: "aliases_dsl_sequence",
            requirement: C.ArgumentRequirement.Required,
            description: "The aliases of the task, specified via the Sequence DSL.",
        },
        {
            name: "field_mapping_dsl",
            requirement: C.ArgumentRequirement.Required,
            description: "The field mapping of the task, specified via the Mapping DSL.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Helper",
        },
    ]}
>

Creates a new task in the specified list with the specified aliases and field mapping.

</Command>

<Command
    command="task nuke"
    args={[
        {
            name: "task_name",
            requirement: C.ArgumentRequirement.Required,
            description: "The name of the task to delete.",
        },
        {
            name: "list_name",
            requirement: C.ArgumentRequirement.Required,
            description: "The name of the list containing the task.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Moderator",
        },
    ]}
>

Deletes the specified task from the specified list. 

Every field of this task will be cleared! Every user who has obtained this task will lose it and all its associated user fields will be cleared irreversibly as well!

</Command>

### Editing

<Command
    command="task edit name"
    args={[
        {
            name: "task_name",
            requirement: C.ArgumentRequirement.Required,
            description: "The name of the task to edit.",
        },
        {
            name: "new_task_name",
            requirement: C.ArgumentRequirement.Required,
            description: "The new name of the task.",
        },
        {
            name: "list_name",
            requirement: C.ArgumentRequirement.Required,
            description: "The name of the list containing the task.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Moderator",
        },
    ]}
>

Changes the name of the specified task.

</Command>

<Command
    command="task edit aliases"
    args={[
        {
            name: "task_name",
            requirement: C.ArgumentRequirement.Required,
            description: "The name of the task to edit.",
        },
        {
            name: "new_task_aliases_dsl_sequence",
            requirement: C.ArgumentRequirement.Required,
            description: "The new aliases of the task, specified via the Sequence DSL.",
        },
        {
            name: "list_name",
            requirement: C.ArgumentRequirement.Required,
            description: "The name of the list containing the task.",
        },
        {
            name: "edit_mode",
            requirement: C.ArgumentRequirement.Required,
            description: "How the current and new aliases are edited together.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Moderator",
        },
    ]}
>

Edits the aliases of the specified task according to the selected edit mode.

</Command>

<Command
    command="task edit field_mapping"
    args={[
        {
            name: "task_name",
            requirement: C.ArgumentRequirement.Required,
            description: "The name of the task to edit.",
        },
        {
            name: "list_name",
            requirement: C.ArgumentRequirement.Required,
            description: "The name of the list containing the task.",
        },
        {
            name: "new_field_mapping_dsl",
            requirement: C.ArgumentRequirement.Required,
            description: "The new field mapping of the task, specified via the Mapping DSL.",
        },
        {
            name: "edit_mode",
            requirement: C.ArgumentRequirement.Required,
            description: "How the current and new field mapping are edited together.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Moderator",
        },
    ]}
>

Edits the field mapping of the specified task according to the selected edit mode.

</Command>

## Bulk

Bulk commands perform a command for many tasks at once. Every option that differs from task to task is specified via a text file instead of a single value, with **one line per task**. Line 1 of every file belongs to the first task, line 2 of every file belongs to the second task, and so on.

Each line is read exactly like the corresponding option of the normal command. For example, a line of `aliases_dsl_sequence_file` is specified via the Sequence DSL, just like `aliases_dsl_sequence` of `/task create`.

For example, suppose three tasks should be created in the list `Main`. The files of `/task bulk create` could then look like this:

`task_name_file`:

```text
Railing Concussions
Pole Kick
Roof Hop
```

`list_name_file`:

```text
Main
Main
Main
```

`aliases_dsl_sequence_file`:

```text
RC
_
RH "Hop Roof"
```

`field_mapping_dsl_file`:

```text
(Location: "Metro Kingdom")
(Location: "Cap Kingdom")
(Location: "Metro Kingdom") (Type: Clip)
```

This creates `Railing Concussions` with the alias `RC`, `Pole Kick` without any aliases and `Roof Hop` with the aliases `RH` and `Hop Roof`, each with the field mapping of its line.

All files of a bulk command must have the **same number of lines**. Empty lines at the end of a file are ignored, unless the file needs them to have as many lines as the first file. A line break at the very end of a file counts as one more, empty line, just like text editors show it. Files of optional options are the exception: they can be left out entirely or have fewer lines than the other files. A missing or empty line in such a file means the same as leaving out the option in the normal command.

The lines are checked in the order in which they are written, and each line is checked against the result of the lines before it. For example, two lines of `/task bulk create` cannot create two tasks with the same name.

Before anything is changed, Jumpedia checks every line and asks for a **confirmation** stating how many tasks are affected. If the confirmation is aborted or not given within 60 seconds, nothing changes.

Bulk commands work in an **all or nothing** manner. If any line fails, Jumpedia shows the error together with the line it occurred in, and none of the lines are applied. Every line is checked again right after confirming, so changes made by others while the confirmation was open are taken into account as well.

Each bulk command requires the same permissions as the normal command. Every file must contain UTF-8 text and cannot be bigger than 100,000 bytes. The community's limits apply as usual.

### Give & Take

<Command
    command="task bulk give"
    args={[
        {
            name: "task_name_or_alias_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the name or alias of a task to give on each line.",
        },
        {
            name: "user_field_mapping_dsl_file",
            requirement: C.ArgumentRequirement.Optional,
            description: "A text file containing the user field mapping to assign on each line, specified via the Mapping DSL. If unspecified, every user field mapping is considered empty.",
        },
        {
            name: "user",
            requirement: C.ArgumentRequirement.Optional,
            description: "The user to give the tasks to. If unspecified, the interacting user.",
        },
        {
            name: "list_name_file",
            requirement: C.ArgumentRequirement.Optional,
            description: "A text file containing the name of the list to search the task in on each line. If unspecified, the interacting user's selected list if specified, otherwise the community's default selected list.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Moderator",
            description: "Required when giving tasks to another user.",
        },
    ]}
>

Gives every task of the specified file to the specified user, marking them as completed. The user field mapping of the same line is also set.

A task can only appear once in the file.

</Command>

<Command
    command="task bulk take"
    args={[
        {
            name: "task_name_or_alias_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the name or alias of a task to take on each line.",
        },
        {
            name: "user",
            requirement: C.ArgumentRequirement.Optional,
            description: "The user to take the tasks from. If unspecified, the interacting user.",
        },
        {
            name: "list_name_file",
            requirement: C.ArgumentRequirement.Optional,
            description: "A text file containing the name of the list to search the task in on each line. If unspecified, the interacting user's selected list if specified, otherwise the community's default selected list.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Moderator",
            description: "Required when taking tasks from another user.",
        },
    ]}
>

Takes every task of the specified file from the specified user, marking them as not completed.

The specified user's user field mappings for the specified tasks are also cleared irreversibly!

A task can only appear once in the file.

</Command>

<Command
    command="task bulk edit_given"
    args={[
        {
            name: "task_name_or_alias_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the name or alias of a task whose user field mapping should be edited on each line.",
        },
        {
            name: "new_user_field_mapping_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the new user field mapping on each line, specified via the Mapping DSL.",
        },
        {
            name: "edit_mode",
            requirement: C.ArgumentRequirement.Required,
            description: "How the current and new user field mapping of each task are edited together.",
        },
        {
            name: "user",
            requirement: C.ArgumentRequirement.Optional,
            description: "The user whose tasks should be edited. If unspecified, the interacting user.",
        },
        {
            name: "list_name_file",
            requirement: C.ArgumentRequirement.Optional,
            description: "A text file containing the name of the list to search the task in on each line. If unspecified, the interacting user's selected list if specified, otherwise the community's default selected list.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Moderator",
            description: "Required when editing another user's tasks.",
        },
    ]}
>

Edits the user field mapping of every task of the specified file for the specified user according to the selected edit mode.

If a task appears on more than one line, its lines are applied one after another in the order in which they are written.

</Command>

### Creation

<Command
    command="task bulk create"
    args={[
        {
            name: "task_name_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the name of a task to create on each line.",
        },
        {
            name: "list_name_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the name of the list to create the task in on each line.",
        },
        {
            name: "aliases_dsl_sequence_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the aliases of the task on each line, specified via the Sequence DSL.",
        },
        {
            name: "field_mapping_dsl_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the field mapping of the task on each line, specified via the Mapping DSL.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Helper",
        },
    ]}
>

Creates a new task for every line of the specified files, with the aliases and field mapping of the same line.

An empty line in `aliases_dsl_sequence_file` means that the task has no aliases, the same as `_`.

The names and aliases of the new tasks must not be in use by any task of the same list, including the tasks created by other lines of the files.

</Command>

### Editing

<Command
    command="task bulk edit_name"
    args={[
        {
            name: "task_name_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the name of a task to edit on each line.",
        },
        {
            name: "new_task_name_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the new name of the task on each line.",
        },
        {
            name: "list_name_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the name of the list containing the task on each line.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Moderator",
        },
    ]}
>

Changes the name of every task of the specified file to the new name of the same line.

A name that is freed up by one line cannot be used as a new name by another line of the same files.

For example, swapping the names of two tasks requires two bulk edits. The first one renames both tasks to temporary names. The second one renames them to their final names.

</Command>

<Command
    command="task bulk edit_aliases"
    args={[
        {
            name: "task_name_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the name of a task to edit on each line.",
        },
        {
            name: "new_aliases_dsl_sequence_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the new aliases of the task on each line, specified via the Sequence DSL.",
        },
        {
            name: "list_name_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the name of the list containing the task on each line.",
        },
        {
            name: "edit_mode",
            requirement: C.ArgumentRequirement.Required,
            description: "How the current and new aliases of each task are edited together.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Moderator",
        },
    ]}
>

Edits the aliases of every task of the specified file according to the selected edit mode.

If a task appears on more than one line, its lines are applied one after another in the order in which they are written.

Aliases removed by one line can be used by a later line. Aliases can therefore be moved from one task to another within the same files, as long as the line removing them comes first.

</Command>

<Command
    command="task bulk edit_field_mapping"
    args={[
        {
            name: "task_name_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the name of a task to edit on each line.",
        },
        {
            name: "list_name_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the name of the list containing the task on each line.",
        },
        {
            name: "new_field_mapping_dsl_file",
            requirement: C.ArgumentRequirement.Required,
            description: "A text file containing the new field mapping of the task on each line, specified via the Mapping DSL.",
        },
        {
            name: "edit_mode",
            requirement: C.ArgumentRequirement.Required,
            description: "How the current and new field mapping of each task are edited together.",
        },
    ]}
    permissions={[
        {
            type: C.RankType.Community,
            level: "Moderator",
        },
    ]}
>

Edits the field mapping of every task of the specified file according to the selected edit mode.

If a task appears on more than one line, its lines are applied one after another in the order in which they are written.

</Command>
