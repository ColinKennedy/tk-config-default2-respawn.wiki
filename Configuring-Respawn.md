## Configuring .respawnrc
This is a collection of all of the settings that can be added to the
`.respawnrc` file. They customize the behavior of Respawn and what 
it is allowed to do to a user's environment. Some variables typically
found in a `.respawnrc` file can also be set by environment variables.

This is the load order for each method.

- `{tk-config-default2-respawn}/.respawnrc` file
- `~/.respawnrc` file
- Environment variables

Later `.respawnrc` files and methods take priority over the previous ones.
In other words, environment variables have the highest priority and 
the `{tk-config-default2-respawn}/.respawnrc` file is the lowest priority.


### auto_installs
_*Default*_: **true**

If set to `true`, this setting will automatically install any visible Rez package
in Shotgun Desktop when the user clicks on a widget. By default, packages
installed this way will always go to the user's local machine in `~/packages`
on Linux/Mac and `%USERPROFILE%\packages` on Windows. The install location
can be customized by changing the [local_packages_path variable](https://github.com/nerdvegas/rez/wiki/Configuring-Rez#local_packages_path)
in `{tk-config-default2-respawn}/.rezconfig`


### internet_downloads
_*Default*_: **true**

If `true` and `auto_installs` is also `true`, missing package dependencies are
downloaded from the Internet any time the user installs a Rez package through
the Shotgun Desktop if they cannot be found on the user's disk.

It's recommended to turn this off unless your studio has open access to online.


### rezzurect_log_path
_*Default*_: **/tmp/.rezzurect**, **C:\\TEMP\\.rezzurect**, **C:\\TMP\\.rezzurect**

The directory where Rezzurect sends all of its logs.

You can also set this path using the
[REZZURECT_LOG_PATH environment variable](#REZZURECT_LOG_PATH).


### rez_package_root
`rez_package_root` is an alternate location for rez_packages to be found by Respawn. 
If no path is given then Respawn will look for the Configuration's rez_packages folder.


### strategy_orders
A strategy is the method of installation for a Rez + Respawn package.
Each key is the name of an individual Rez package. `*` means "all rez packages".

Example syntax:

```yaml
strategy_orders:
    *: local,internet
    maya: link
    nuke: link
```

This effectively means "all applications will try to build themselves to the
user's local disk except for Nuke and Maya, which can only be linked to an
existing installation".

You can also set these values using the
[REZZURECT_STRATEGY_ORDER environment variable](#REZZURECT_STRATEGY_ORDER).


## Environment Variables
### Shared Rez Environment Variables
#### REZ_CONFIG_FILE
Respawn uses the `REZ_CONFIG_FILE` environment variable to add Configuration
settings into Shotgun Toolkit. You have the option to be able to set your own
`REZ_CONFIG_FILE` location for testing but it is not recommended for production
use because a change to the file at this location could cause Respawn to become
unstable.

Bash:
```bash
export REZ_CONFIG_FILE=/some/third/party/path/.rezconfig
```

Windows:
```dos
set REZ_CONFIG_FILE=C:\some\third\party\path\.rezconfig
```

### Respawn Environment Variables
#### RESPAWN_PYTHONPATH / REZZURECT_LOCATION
`RESPAWN_PYTHONPATH` is the most important environment variable in Respawn
because it is what lets Respawn's Rez packages see the `rezzurect` Python package.

Likewise, `REZZURECT_LOCATION` needs to be set to the parent directory where
the `rezzurect` package lives.

When you're working with Respawn directly with Shotgun, these variables don't
need to be set but it is required for rez commands like `rez-build` and
`rez-release` to work on the command-line. If you are a developer and have not
set up this variable, head to
[Working With Respawn From The Command-Line](Getting-Started-For-Developers#Working-With-Respawn-From-The-Command-Line).


#### RESPAWN_REZ_PACKAGE_ROOT
`RESPAWN_REZ_PACKAGE_ROOT`

This environment variable should always point to a directory where your
Rez package definitions. If no path is given then Respawn will look for the
Configuration's `rez_packages` folder.


#### RESPAWN_AUTO_INSTALLS
`RESPAWN_AUTO_INSTALLS`

Same as [auto_installs](#auto_installs)

### Rezzurect Environment Variables
#### REZZURECT_LOG_PATH
_*Default*_: **/tmp/.rezzurect**, **C:\\TEMP\\.rezzurect**, **C:\\TMP\\.rezzurect**

`REZZURECT_LOG_PATH`is the directory where Rezzurect sends all of its logs.


#### REZZURECT_CUSTOM_KEY_XXX
`REZZURECT_CUSTOM_KEY_XXX` lets you define arbitrary strings which you can then
use in Rezzurect or any Rez package that lists [respawn_includes](https://github.com/ColinKennedy/rez_packages-respawn/tree/master/respawn_includes/1.0.0)
in its [package.py requires attribute](https://github.com/ColinKennedy/rez_packages-respawn/blob/master/nuke_installation/10.5v8/package.py#L20).


Custom keys are very useful for referring to code in and outside of a a Respawn
Configuration. The [Linking Code From Respawn](Referring-To-Custom-Locations#Linking-Code-From-Respawn)
page explains how to use these custom keys, in detail.


#### REZZURECT_STRATEGY_ORDERS
`REZZURECT_STRATEGY_ORDERS` / `REZZURECT_{XXX}_STRATEGY_ORDERS`

This environment variable controls the order that Rez packages are
auto-installed. if [auto_installs](#auto_installs) is `false` then these two
environment variables do nothing.

Examples:

	REZZURECT_STRATEGY_ORDERS = "link,local,internet" will try to find an
	installed version of the Rez package in common installation directories
	(e.g. "C:\Program Files") before trying to build the package, itself.

	REZZURECT_STRATEGY_NUKE_ORDERS = "link" will make it so that Nuke and only
	Nuke must be installed on the user's machine.

	This works because, when an environment variable is defined, only the
	listed strategies will be used.
