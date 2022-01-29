# allow-list

## Location of the allow-list

TODO

One idea is a directory .mossel where the configuration is stored.
There may be .mossel directories in several places.
E.g general configuration in an installation directory,
user-specific configuration in the home directory,
project-specific configuration in a project directory,

Each .mossel directory may contain a file `allow-list.toml`.

The resulting allow-list is the combination of the files.
TODO: Specify how this combination works.

An allow-list.toml file contains a list of allowed commands.

A single command has a name, a type, and other properties depending on the type.

The name is the unique identifier of the command.
The command can be called from the mossel prompt by its name.

The type specifies how a command is implemented.

## Types of commands

### builtin

The `builtin` type means that the command is a part of mossel itself.

See [builtin-commands](builtin-commands) for a list of the supported builtin commands.

### mosh

The `mosh` type means that the command is implemented as a mossel script.

See [command-type/mosh](command-type/mosh) for an explanation how to write such scripts.

### python

The `python` type means that the command is implemented as a Python (3) script.

See [command-type/python](command-type/python) for an explanation how to write such scripts.

### shell

The `shell` type means that the command is implemented as a script for another command-line shell
such as CMD.EXE, bash or PowerShell.
The type of that shell has to be specified as a property.

See [command-type/shell](command-type/shell) for an explanation how to write such scripts.

### executable

The `executable` type means that the command is implemented as an executable program.

See [command-type/executable](command-type/executable) for an explanation how to write such scripts.

### alias

An alias/synonym for another command.

See [command-type/alias](command-type/alias) for an explanation how to define aliases.

## Example

TODO: Show an example.

