# General Syntax for the shell and `.mosh` scripts

## Cheat sheet

* Builtin commands and options are case-sensitive.
* Builtin commands must be written lower-case.
* Simple file names don't need quotes.
* File and directory names containing special characters can be written in quotes, either `'`single`'` or `"`double`"`.
* You can write `C:\temp` or `C:/temp`.
* File and directory names must not contain the characters  `/` or `\`. If you are need to process such files, mossel is not the right choice.
* Scripts and every text is expected to be UTF-8 encoded.
* The `\` character has no special meaning.
* Variables used in a script are local - use the `export` command to export the variables to the caller.
* The scope of `if` statements etc is defined by indentation (like in Python). Tabs are not allowed.



