This guide will go over the first steps that any studio will likely have to do in order to use Respawn

## Installation
- Clone this repository:

```
git clone --recursive https://github.com/ColinKennedy/tk-config-default2-respawn.git ~/configs/tk-config-default2-respawn
```

- Log onto your Shotgun website and add a new Pipeline Configuration entry for your studio and assign a descriptor to it.

![shotgun_pipeline_configuration_banner](https://user-images.githubusercontent.com/10103049/48308314-ed2a5c00-e52f-11e8-8271-df22f7807886.png)

- For now, assign only yourself to it. You can always assign to Project(s) once everything is working.


## Locking Everything Down
### Versions
Respawn comes with a number of Rez packages and versions. By default, Respawn keeps shows all software in the Shotgun Desktop. It's up to use to restrict the Apps/Versions that you don't want the user to see.

To do that, in the Shotgun website, navigate to the Software Entity page.

![shotgun_pipeline_software_page](https://user-images.githubusercontent.com/10103049/48308370-097ac880-e531-11e8-90b0-5e810b22fab4.png)

All of the Respawn-Rez packages are tied to an engine (it's not a requirement, that's just how it is to start. See [Adding Custom Software](Adding-Software#Adding-Custom-Software) for more details on that). For example, to restrict the Shotgun Desktop to only display `Nuke` versions 10.5v8 and 11.2v3, Just type in `10.5v8,11.2v3` into the `Versions` column. Refresh Shotgun Desktop and the Respawn-Rez package versions for Nuke will not longer be displayed.

### Auto-Installation Behavior
On top of coming with Rez packages, Respawn is also set to be "wide-open", by default. That means that if a user clicks a version of Maya in the Shotgun Desktop and Respawn detects that the user hasn't installed that Rez package yet, it will be automatically installed for the user. Respawn will even try to download packages that it's missing from the Internet, if needed.

To disable this, open `{tk-config-default2-respawn}/.respawnrc` and add the following line:

```yaml
allow_auto_install: false
```

If you'd like to allow Respawn to auto-install but don't want it to use the Internet, add this line to `{tk-config-default2-respawn}/.respawnrc`:

```yaml
allow_internet_downloads: false
```

For more information on all of the `.respawnrc` options, check out [the .respawnrc reference](Configuring-Respawn#Configuring-.respawnrc).

## Next Steps
Once you have your preferred line-up of Software and versions set up, you'll probably want to begin adding your own tools and deploying Rez packages. If so, continue onto: [Getting Started For Developers](Getting-Started-For-Developers).