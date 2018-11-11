## Respawn Hooks
If you are using Respawn through Shotgun Desktop and you try to click on an App/Version that you don't have installed as a package, Respawn will attempt to install it for you. If you have Internet, Respawn will even grab that version from online. Respawn can do this because it uses the [hook_app_launch Shotgun hook](https://support.shotgunsoftware.com/hc/en-us/articles/219032968-Application-Launcher) to run `{tk-config-default2-respawn/hooks/app_launch.py`. That Python file adds several paths that Respawn needs in order to run.

If you're just using a Rez from shell (e.g. `rez-build`, `rez-release`, etc.) though, you must add a few paths to be able to work with the Rez packages that come with Respawn.

Bash:
```bash
export RESPAWN_PYTHONPATH={tk-config-default2-respawn}/vendors:{tk-config-default2-respawn}/vendors/rez-2.23.1-py2.7
```

Windows:
```dos
set RESPAWN_PYTHONPATH={tk-config-default2-respawn}/vendors;{tk-config-default2-respawn}/vendors/rez-2.23.1-py2.7
```

Of course, `{tk-config-default2-respawn}` will depend on where you've cloned your Respawn Configuration. Replace it as-needed.

To check that this worked, go to `{tk-config-default2-respawn}/rez_packages/respawn_includes/1.0.0` and run `rez-build --install`. If this build succeeds then you are ready to use Rez + Respawn from your shell. You should be able to run `rez-release` as well, provided that you've [already set your release_packages_path](Developer-Workflow#Setting-A-Release-Path-Area)
