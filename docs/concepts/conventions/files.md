---
title: Files
description: Conventions for text files used in Jumpedia commands.
sidebar_position: 3
---

## Text Files

Some command options take a text file instead of a single value. Every file must contain UTF-8 text and cannot be bigger than 100,000 bytes.

## Bulk Files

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
