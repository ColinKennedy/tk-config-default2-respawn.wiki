Respawn piggybacks off of many Rez concepts. Rez lets you define a release path
using a `.rezconfig` file or by defining the `REZ_RELEASE_PACKAGES_PATH` variable
(In Rez's documentation this is referred to as `REZ_{XXX}` syntax).

Respawn works the exact same way but also adds another `.rezconfig` located at
`{tk-config-default2-respawn}/.rezconfig` so that each Configuration can have
its own settings. This is done to keep the Configuration as self-contained as
possible and minimize any setup needed on an artist's machine.

Anything that you can do with a regular `.rezconfig` file, you can do with
`{tk-config-default2-respawn}/.rezconfig`.
