Respawn tries to be as self-contained as possible. This makes deployment and
sourcing code easy but also tends to make developing with Respawn inconvenient.

This section is devoted to all of the different ways that Respawn can be changed
in order to refer to files/code outside of the Respawn Configuration.


## Externalizing Rezzurect
If you're making frequent changes to Rezzurect or a Rez package, it's a good
idea to clone the `rezzurect` package and just have Respawn point to it.

```bash
git clone https://github.com/ColinKennedy/rezzurect.git /some/location/rezzurect

# Add this next line in your ~/.bashrc to make it permanent, for example
export REZZURECT_LOCATION=/some/location
```

Now, any time Respawn calls or uses Rezzurect or you are working with a Rez
package that Respawn provides, your cloned copy at `/some/location/rezzurect`
will be used instead.

Important:

	This is not recommended for production use. Basically only use this for
	development and testing.


## Externalizing Rez Packages
Respawn comes with its own Rez packages in the
`{tk-config-default2-respawn}/rez_packages` folder. If you want Respawn to look
for Rez packages in another location, you have a few options:

- In `{tk-config-default2-respawn}/.respawnrc`, add a new key called
  `rez_package_root` and point it any directory that you want.
- If you don't want to modify an existing pipeline configuration and just want
  to have the change apply to yourself, use `~/.respawnrc`, instead.
- Alternatively, use the `export RESPAWN_REZ_PACKAGES_ROOT=/some/other/location`
  environment variable.


## Externalizing .rezconfig
Respawn comes with a configuration file which it uses to define Rez-specific
settings. It's located at `{tk-config-default2-respawn}/.rezconfig`. To define
your own location, all you need to do is set the `REZ_CONFIG_FILE` environment
variables as you normally would, like so:
`export REZ_CONFIG_FILE=/some/other/location/.rezconfig`.

All of the ways to load and override `.rezconfig` files is details [in Rez's
"Configuring Rez" documentation](https://github.com/nerdvegas/rez/wiki/Configuring-Rez#overview)
