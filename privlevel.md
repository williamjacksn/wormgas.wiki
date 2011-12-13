Administrative commands can only be used if the user sending the command has the
appropriate privileges to do so. Privlevels are managed using the
[`!config`](config) command. For example, to grant privlevel 2 to the user with
IRC nickname `William`:

    !config privlevel:William 2

And to revoke privileges:

    !config privlevel:William -1

Privlevels are cumulative. A user with privlevel 2 can use all commands that
require a privlevel less than or equal to 2. Individual command help pages in
this wiki will specify if a particular privlevel is required to use the command.
