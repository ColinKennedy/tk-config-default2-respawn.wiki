This section assumes prior, beginner knowledge of Rez. If you have not already,
read through the [Basic Concepts](https://github.com/nerdvegas/rez/wiki/Basic-Concepts)
and [Package Definition Guide](https://github.com/nerdvegas/rez/wiki/Package-Definition-Guide)
so that you can better understand this page.

Also, Respawn assumes basic administrator knowledge of [Shotgun](https://www.shotgunsoftware.com/).
In particular, review Shotgun's [Cloud Configuration Webinar](https://www.youtube.com/watch?v=5nRZ5GgcOnk&list=PL9f6R0sm_zAzLLByryYL3bHcbHKMmS-9o&index=8)
and review the "Software" Entity and understand how it works.


## Initial Setup
This section and its sub-sections can be seen as additional reading 
from the [Getting Started](Getting-Started) guide.
Information that provided here only needs to be configured one time.

The most important thing to understand is that Respawn doesn't know about
your studio's pipeline. As a developer, you must hook Respawn up so that
it can be used at your studio. This section goes over how to make Respawn work
as quickly as possible so that you can begin adding packages and tools onto it.
Other sections will go over specifics on how to hook Respawn into your
studio's existing tools. See [Adding Code](TODO URL HERE)
for advanced details on that.

This section will go over how to create a staging area and a release path.
The release path is the path where artists can find and use Rez packages
that are ready to hit production. The staging area is where a developer can
make changes to their production tools without it affecting artists.


### Making A Local Staging Area
One of the first things that a developer would want to do when starting with
Respawn is to know how to clone it and experiment without affecting production.
We will call this your "staging area".

First, clone Respawn to somewhere on-disk.

```bash
git clone --recursive https://github.com/ColinKennedy/tk-config-default2-respawn.git /path/to/where/you/cloned/tk-config-default2-respawn
```

Next, add a new Pipeline Configuration to your Shotgun site, give it a name
like "Dev", and assign the Configuration to yourself. Lastly, add the path to
wherever you installed the Configuration into Shotgun's "Descriptor" Field.

![configuration_dev_screenshot_cropped](https://user-images.githubusercontent.com/10103049/47617140-b9b0f180-da9a-11e8-87c0-94e9bd6bdc94.jpg)

```
sgtk:descriptor:dev?path=/path/to/where/you/cloned/tk-config-default2-respawn
```

Now when you reload Shotgun Desktop with the new "Dev" configuration, you'll be
sourcing your cloned Respawn repository. Respawn ships with several Rez packages
and Shotgun Desktop is set to display those Rez packages in the GUI. When you
first load Respawn, you may ese software options that are not installed on your
system currently. This is normal. In the next few sections, we'll talk about
how to control which Rez Packages and Software are shown to the user.


### Setting A Release Path Area
Before we can deploy new Rez packages, we need to tell Respawn where to deploy those packages.

When you're done writing a Rez package, you're probably going to want Rez to
build that package on a network location where others can access and use it.

Rez has a lot of documentation already on how to do this. Most methods involve
creating a `.rezconfig` file, which is a YAML/JSON file used to add custom user
settings. Here are some helpful links on the different `.rezconfig` options:

[Commandline Tool](https://github.com/nerdvegas/rez/wiki/Configuring-Rez#commandline-tool)

[release packages path](https://github.com/nerdvegas/rez/wiki/Configuring-Rez#release_packages_path)

[packages path](https://github.com/nerdvegas/rez/wiki/Configuring-Rez#packages_path)

The above links should have given you a grasp on what `.rezconfig` is and how
Rez uses it. Now create your own `~/.rezconfig` and add a `release_packages_path`
line to it.

```yaml
release_packages_path: /some/network/location
```

`.rezconfig` can be YAML or JSON syntax (though YAML is preferred by Rez).

Once this is done, your personal user is set up to deploy packages to
`/some/network/location`. The last step is to tell Respawn to look in
`/some/network/location` for Rez packages.

In the `{tk-config-default2-respawn}/.rezconfig` file, add this line:

```yaml
packages_path:
    - /some/network/location
```

Now that Respawn looks for packages in the same directory that you release them,
any time you run `rez-release`, your studio's Respawn Configuration will
will immediately pick up those changes and use them.

## Working With Respawn From The Command Line
Respawn sets various paths on-startup so that artists don't have to. But if you
are a developer and you want to work with the Rez packages that Respawn ships with
then you must add them, yourself.

Add the following line to your shell so that you can run `rez-build`, 
`rez-release`, etc on Respawn's Rez packages.

Bash (`~/.bashrc`): 
```bash
export RESPAWN_PYTHONPATH={tk-config-default2-respawn}/vendors/rez-2.23.1-py2.7
export REZZURECT_LOCATION={tk-config-default2-respawn}/vendors
```

Windows (In the [Environment Variables window or from a shell](https://superuser.com/a/949577)):
```dos
set RESPAWN_PYTHONPATH={tk-config-default2-respawn}/vendors/rez-2.23.1-py2.7
set REZZURECT_LOCATION={tk-config-default2-respawn}/vendors
```

## What's Next
You may be wondering why Respawn has its own `.rezconfig` file. If so, head to
[Customizing Deployment](Customizing-Deployment) to learn more.

Finally, once you have written a package and want to to deploy it, head over
to the [Releasing Packages](Releasing-Packages) page to learn how.
