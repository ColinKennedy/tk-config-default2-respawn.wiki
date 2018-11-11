## Respawn Hooks
If you are using Respawn through Shotgun Desktop and you try to click on
an App/Version that you don't have installed as a package, Respawn will attempt
to install it for you. If you have Internet, Respawn will even grab that version
from online. Respawn can do this because it uses the
[hook_app_launch Shotgun hook](https://support.shotgunsoftware.com/hc/en-us/articles/219032968-Application-Launcher)
to run `{tk-config-default2-respawn/hooks/app_launch.py`. That Python file
adds several paths that Respawn needs in order to run.

If you're just using a Rez from shell (e.g. `rez-build`, `rez-release`, etc.)
though, you must add a few paths to be able to work with the Rez packages that
come with Respawn.

Bash:
```bash
export RESPAWN_PYTHONPATH={tk-config-default2-respawn}/vendors/rez-2.23.1-py2.7
export REZZURECT_LOCATION={tk-config-default2-respawn}/vendors
```

Windows:
```dos
set RESPAWN_PYTHONPATH={tk-config-default2-respawn}/vendors/rez-2.23.1-py2.7
set REZZURECT_LOCATION={tk-config-default2-respawn}/vendors
```

Of course, `{tk-config-default2-respawn}` will depend on where you've cloned
your Respawn Configuration. Replace it as-needed.

To check that this worked, go to
`{tk-config-default2-respawn}/rez_packages/respawn_includes/1.0.0` and run
`rez-build --install`. If this build succeeds then you are ready to use
Rez + Respawn from your shell. You should be able to run `rez-release` as well,
provided that you've
[already set your release_packages_path](Developer-Workflow#Setting-A-Release-Path-Area)


## A Quick Explanation About Respawn's Rez Packages
When you load Shotgun Desktop in Respawn for the first time, you'll notice that
several software packages and versions are provided by default.

Shotgun's default Pipeline Configuration, tk-config-default2, is written to
search for installed software on the user's machine and show them
as available options. Respawn works the same way but, instead of searching for
installed software, Respawn searches for packages found in the
`{tk-config-default2-respawn}/rez_packages` folder. That way we know that
anything the user clicks on will be controlled and managed by a Rez package,
under the hood.

Any folder that contains the following structure

`{tk-config-default2-respawn}/rez_packages/{package_name}/{package_version}/package.py`
will be picked up as an available Rez package.


## Displaying And Filtering Rez Packages In Shotgun And Shotgun Desktop
Basically Respawn uses Shotgun Entities to decide what software and how to
display them exactly the way that Shotgun intended. All regular administrator
knowledge on Shotgun applies here.

You can filter out specific products and versions exactly the same way on
your Shotgun site's Software Entity page as you normally would and Respawn will
pick up your settings.

See the [Configuring the software in Shotgun Desktop](https://support.shotgunsoftware.com/hc/en-us/articles/115000067493#Configuring%20the%20software%20in%20Shotgun%20Desktop)
page for information on how to do this.
