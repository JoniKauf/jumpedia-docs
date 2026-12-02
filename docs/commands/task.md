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

The lines are checked in the order in which they are written, and each line is checked against the result of the lines before it. If any line fails, Jumpedia shows the error together with the line it occurred in, and none of the lines are applied.

A task can only appear once in the file.

The n-th command goes through each file and uses the n-th line as its data. For example, the first command goes through each file and sees the first line of every file as its data.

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

The lines are checked in the order in which they are written, and each line is checked against the result of the lines before it. If any line fails, Jumpedia shows the error together with the line it occurred in, and none of the lines are applied.

The specified user's user field mappings for the specified tasks are also cleared irreversibly!

A task can only appear once in the file.

The n-th command goes through each file and uses the n-th line as its data. For example, the first command goes through each file and sees the first line of every file as its data.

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

The lines are checked in the order in which they are written, and each line is checked against the result of the lines before it. If any line fails, Jumpedia shows the error together with the line it occurred in, and none of the lines are applied.

If a task appears on more than one line, its lines are applied one after another in the order in which they are written.

The n-th command goes through each file and uses the n-th line as its data. For example, the first command goes through each file and sees the first line of every file as its data.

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

The lines are checked in the order in which they are written, and each line is checked against the result of the lines before it. If any line fails, Jumpedia shows the error together with the line it occurred in, and none of the lines are applied.

An empty line in `aliases_dsl_sequence_file` means that the task has no aliases, the same as `_`.

The names and aliases of the new tasks must not be in use by any task of the same list, including the tasks created by other lines of the files.

The n-th command goes through each file and uses the n-th line as its data. For example, the first command goes through each file and sees the first line of every file as its data.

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

The lines are checked in the order in which they are written, and each line is checked against the result of the lines before it. If any line fails, Jumpedia shows the error together with the line it occurred in, and none of the lines are applied.

A name that is freed up by one line cannot be used as a new name by another line of the same files.

For example, swapping the names of two tasks requires two bulk edits. The first one renames both tasks to temporary names. The second one renames them to their final names.

The n-th command goes through each file and uses the n-th line as its data. For example, the first command goes through each file and sees the first line of every file as its data.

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

The lines are checked in the order in which they are written, and each line is checked against the result of the lines before it. If any line fails, Jumpedia shows the error together with the line it occurred in, and none of the lines are applied.

If a task appears on more than one line, its lines are applied one after another in the order in which they are written.

Aliases removed by one line can be used by a later line. Aliases can therefore be moved from one task to another within the same files, as long as the line removing them comes first.

The n-th command goes through each file and uses the n-th line as its data. For example, the first command goes through each file and sees the first line of every file as its data.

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

The lines are checked in the order in which they are written, and each line is checked against the result of the lines before it. If any line fails, Jumpedia shows the error together with the line it occurred in, and none of the lines are applied.

If a task appears on more than one line, its lines are applied one after another in the order in which they are written.

The n-th command goes through each file and uses the n-th line as its data. For example, the first command goes through each file and sees the first line of every file as its data.

</Command>
