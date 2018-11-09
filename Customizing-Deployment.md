Respawn piggybacks off of many Rez concepts. Rez lets you define the deployment area using
a `.rezconfig` file or by defining the `REZ_RELEASE_PACKAGES_PATH` variable 
(In Rez's documentation this is referred to as `REZ_{XXX}` syntax).
Rez sources the `.rezconfig` file first and is further overwritten if an environment variable
of the same name is found. 

Respawn works the exact same way but also adds another `.rezconfig` located at 
`{tk-config-default2-respawn}/.rezconfig` so that each Configuration knows where the deployment area.

