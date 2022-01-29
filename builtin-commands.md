# List of the builtin command

The following builtin commands are working more or less the same as in CMD.

The syntax is case-sensitive. All commands have to be written in lower-case.

## `cd` - change directory

Syntax:

    cd path

Change the current working directory. *path* must be an existing directory.

On Windows, both `\` and `/` can be used to separate directories.  

Different from CMD, if *path* contains a drive letter, than this works like `CD /D path` in CMD.EXE.

## `dir` - list directory contents

Syntax:

    dir options pattern
    dir options [pattern, ...]

Show a directory listing.

## `ls` - list directory contents

`ls` is an alias for `dir`, so except from the keyword, the syntax is the same.
