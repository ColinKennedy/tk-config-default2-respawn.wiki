## Environment Variables
### RESPAWN_PYTHONPATH
`RESPAWN_PYTHONPATH` is the most important environment variable in Respawn because it is responsible

RESPAWN_REZ_PACKAGE_ROOT

        'REZZURECT_LOG_PATH', os.path.join(tempfile.gettempdir(), '.rezzurect'))

REZZURECT_STRATEGY_ORDER
REZZURECT_STRATEGY_XXX_ORDER

REZZURECT_CUSTOM_KEY_XXX


## Configuring .respawnrc
This is a collection of all of the settings that can be added to the `{tk-config-default2-respawn}/.respawnrc` file. They customize the behavior of Respawn and what is it allowed to do to a user's environment.

### auto_installs
_*Default*_: **true**

If set to `true`, this setting will automatically install any Rez package visible in Shotgun Desktop. By default, packages installed this way will always go to the user's local machine in `~/packages` on Linux/Mac and `%USERPROFILE%\packages` on Windows. The install location can be customized by changing the [local_packages_path variable](https://github.com/nerdvegas/rez/wiki/Configuring-Rez#local_packages_path) in `{tk-config-default2-respawn}/.reconfig`


### internet_downloads
_*Default*_: **true**

If `true` and `auto_installs` is also `true`, any time the user installs a Rez package through the Shotgun Desktop, missing package dependencies (such as install files) are downloaded from the Internet if they cannot be found on the user's disk. It's recommended to turn this off unless your studio has open access to online.