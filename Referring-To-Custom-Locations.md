## Adding Code To Respawn
Say for example, you have a Python module located in `~/my_modules/my_tool.py`
and you want `my_tool` to become importable in Nuke. One easy way that you can do this
is to add the `~/my_modules` folder to the `nuke` Rez package's `PYTHONPATH`.

### Hard-Coding Directories
Go to `{tk-config-default2-respawn}/rez_packages/nuke/11.2v3/package.py` and add
```python
env.PYTHONPATH.append('~/my_modules')
```

to the `commands()` function.

Now move/remove the installed `nuke` package folder (which will usually be 
`~/packages/nuke`) and rebuild the nuke package. The next time you reload
Shotgun Desktop and launch Nuke, you should now be able to import `my_tool.py`
in the Nuke script editor:

```python
import my_tool
```

And that actually is all there is to it. The rest of this page will go over 
different strategies to make extending environment variables easier or 
better designed but just know that, at its core, every strategy boils down
to just adding environment variables like we have done just now.

If you have any issues getting the above to work, it's possible that you
aren't sourcing the `nuke` package from `~/packages/nuke`. See 
[Local Package Installs](https://github.com/nerdvegas/rez/wiki/Building-Packages#local-package-installs))
for more details.


### Adding To Multiple Package Versions At Once
Adding code to the `package.py` file is nice but that can get easily out of
hand if you had, for example, 20 versions of different packages to update.

There needs to be a simple way to share code across different Rez packages.
Respawn comes with a Python package called "Rezzurect" which makes this easy.

Rezzurect is a series of Python classes and funtions which are shared across 
Rez packages. It's a one-stop-shop that handles many things, including adding 
environment variables and aliases.

In our previous example, pretend for a moment we wanted to make `my_tool.py`
available to all of our Nuke Rez packages across all of supported OSes.
To do this, open

`{tk-config-default2-respawn}/vendors/rezzurect/adapters/nuke/nuke_setting.py`

In there is a single class called "CommonNukeSettingAdapter". Add the same
`env.PYTHONPATH.append` command from before inside of it.


```python
class CommonNukeSettingAdapter(common_setting.BaseAdapter):

    # ... more code

    def execute(self):
        super(CommonNukeSettingAdapter, self).execute()

        env.PYTHONPATH.append('~/my_modules')
```

Now, delete your old installed `nuke` Rez package again (the `~/packages/nuke` folder again), 
refresh Shotgun Desktop, and load any version of Nuke, you can import your `my_tool.py`.

Note:

    The reason why we have to delete installed packages whenever we make
    changes to Rezzurect is because Respawn copies Rezzurect directly 
    into Rez packages whenever that package is built. Normally this is a 
    great idea because it keeps built Rez packages self-contained.

    That said, if you're making a lot of changes to Rezzurect, this "feature"
    can be a bit frustrating for developers. For temporary changes or development,
    it's a good idea to link to an external copy of Rezzurect. That way you can keep
    making changes to the external copy of Rezzurect without constantly deleting
    installed packages. 

See [Externalizing Rezzurect](Externalizing-Respawn#Externalizing-Rezzurect) for details.


**Important:**

    If you want to set paths but only for certain OSes, repeat the same steps but 
    add environment variables to `nuke_setting_{OSTYPE}.py` instead.
    (Example: Add it to `nuke_setting_windows.py` in the
    `WindowsNukeSettingAdapter` class, instead.)

For future reference, all Rez packages that share code will follow the same folder structure.
So if you're ever in-doubt about where to add aliases and environment
variables, just look in:

    `{tk-config-default2-respawn}/vendors/rezzurect/adapters/{package}/{package}_setting(_{OSTYPE}).py`


### Referencing Code Within The Respawn Configuration
In Shotgun, Pipeline Configurations can be hosted on-disk or on a git server
and cloned directly to the user's local machine.

According to [Shotgun's Documentation](https://support.shotgunsoftware.com/hc/en-us/articles/115000067493-Integrations-Admin-Guide), 
if a Pipeline Configuration is cloned, it gets added to the user's local
directory and given a name automatically.

Root directories by OS:
```
OS X: ~/Library/Caches/Shotgun/<site_name>
Windows: %APPDATA%\Shotgun\<site_name>
Linux: ~/.shotgun/<site_name>
```

Like the previous example, imagine if we wanted to add `my_tool.py` directly
into the Respawn repository, and then add that path to PYTHONPATH.
How would we do that? Pipeline Configurations can be installed basically
anywhere so it would be difficult to know the path ahead of time.

The answer to this problem is to use Rezzurect.


Pretend `my_tool.py` was located at:

`{tk-config-default2-respawn}/my_module/my_tool.py`

To make sure we get the correct path no matter how the Pipeline Configuration
is cloned on-disk, we'll use the same syntax as before but also include a
fancy command that Rezzurect comes with.

```python
from ...utils import resolver


class CommonNukeSettingAdapter(common_setting.BaseAdapter):

    # ... more code

    def execute(self):
        super(CommonNukeSettingAdapter, self).execute()
        env.PYTHONPATH.append(resolver.expand('{respawn_root}/my_module'))
```

`resolver.expand` is a command that we'll examine more later. For now, just know 
that `{respawn_root}` is a special key that means "wherever this 
configuration lives on-disk". When you feed it into `resolver.expand`, 
`{respawn_root}`will always get the correct path to the Respawn repo, no matter what.

You can define your own keys too, which has some interesting uses. 
See [Linking Code From Respawn](#Linking-Code-From-Respawn) for more details.


### Linking Code From Respawn
So far we have the following ways to add environment variables
- As raw paths
- As raw paths + you can add them to multiple Rez packages at once
- As paths that are relative to Respawn's location on-disk.

The last method is to be able to link to paths outside of Respawn. We can do
this easily using `resolver.expand`. All you have to do to leverage its power
is to define our own custom key.


#### Adding Custom Keys
Adding and managing keys can be done a number of different ways.

- [From A ~/.respawnrc File](#From-A-~/.respawnrc-File)
- [From A {tk-config-default2-respawn}/.respawnrc File](#From-a-{tk-config-default2-respawn}/.respawnrc-File)
- [From Environment Variables](#From-Environment-Variables)
- [From Shotgun](#From-Shotgun)


##### From A ~/.respawnrc File
A .respawnrc file is a JSON or YAML file that defines data which Respawn needs
to run. Just create a file called `.respawnrc` and give it these lines:

```yaml
keys:
    a_root: /dir/to/repository_a
```

Add your new `.respawnrc` file to the appropriate location for your OS:

```
Linux/Mac: ~/.respawnrc
Windows: %USERPROFILE%\.respawnrc
```

Now you should have a key called `{a_root}` defined just for your user. 
Respawn can pick this new custom key up and use it immediately


##### From A {tk-config-default2-respawn}/.respawnrc File
The `{tk-config-default2-respawn}/.respawnrc` works exactly the same as 
[From A ~/.respawnrc File](#From-A-~/.respawnrc-File). The only difference is
that instead of adding keys for an individual user, it will add keys to the
Respawn Configuration and will be accessible to any user who sources it into
Shotgun Desktop.


##### From Environment Variables
Any environment variable matching this pattern will be added as a custom key.

`REZZURECT_CUSTOM_KEY_XXX` or
`REZZURECT_CUSTOM_KEY_{NAME}` where `{NAME}` is whatever you want.

**Important:**

	`REZZURECT_CUSTOM_KEY_{NAME}` is case-sensitive. For example:
	`REZZURECT_CUSTOM_KEY_FOOBAR` will define a custom key called `FOOBAR` and 
	`REZZURECT_CUSTOM_KEY_fooBar` will define a custom key called `fooBar` and 
	`REZZURECT_CUSTOM_KEY_fooBar` will define another custom key called `FooBar`.
	

##### From Shotgun
The `.respawnrc` config file is simple and convenient but it has a major flaw.
If you need to distribute a beta to some custom path, you'd have to make a 
complete copy of Respawn just to change maybe one or two paths in the 
`.respawnrc` file to the new beta location.

To avoid having to do that, Respawn lets you add keys from the Shotgun Web App.

Setup:

1. Create a dict, write in all your keys, and then convert it into a JSON string.
   Or just write the JSON string from hand, if you're a badass.
2. Add a new Field to the Pipeline Configuration Entity and call it "respawn_keys"
3. Paste in your JSON string into its "respawn_keys" Field for the Pipeline
   Configuration that you're using to source Respawn.

Now your Pipeline Configuration will have custom keys defined which you can use
any way you'd like. You could have the same Respawn Configuration point to
completely different code-bases just by duplicating an existing Configuration,
and changing the "respawn_keys" Field, right from the Shotgun Web App.


#### Reserved Keys
`respawn_root` - This key points to where tk-config-default2-respawn lives, on-disk.


### Key Load Order
The different methods listed above load in the following order (from first to last).

- Pipeline Configuration's .respawnrc file
- Shotgun "respawn_keys" Field
- ~/.respawnrc file
- Environment variables

Any key defined in later load methods will override any previous key definitions.


Note:

    To delete a key that was defined in a load method, you must set 
	the key to empty (e.g.  `foo: ""`) in one of the later loading methods.


### Which Key Method To Use
Shotgun and the different .respawnrc file locations each have their own
advantages and disadvantages.

The Pipeline Configuration `.respawnrc` file is good to add keys that won't change
or are unlikely to change. Shotgun is great for making lots of variations that
multiple users can take advantage of immediately. You can even make use of
Shotgun's ability to restrict Pipeline Configurations to specific projects and
users to get fancy with your keys.


Here is a flowchart to summarize the different options:



                            +---------------------------------+
                            |                                 |
                            |    Is the override meant for    |
                        +---+  your user or multiple people?  +-------+
                        |   |                                 |       |
                        |   +---------------------------------+       |
                        +                                             +

                     Just me                                   Multiple people

                        +                                             +
                        |                                             |
                        |                                             |
                        |                                             |
        +---------------+--------------+              +---------------+----------------+
        |                              |              |                                |
        |  Is the override temporary?  |              |  Do you need to make multiple  |
        |                              |              |        override variants?      |
        +--+------------------------+--+              |                                |
           |                        |                 +--+--------------------------+--+
           |                        |                    |                          |
           +                        +                    +                          +

           No                      Yes                   No                        Yes

           +                        +                    +                          +
           |                        |                    |                          |
           |                        |                    |                          |
           |                        |                    |                          |
           |                        |                    |                          |
           |                        |                    |                          |
     +-----+-----+         +--------+-------+            |                    +-----+-----+
     |Use Shotgun|         |Use ~/.respawnrc|            |                    |Use Shotgun|
     +-----------+         +----------------+            |                    +-----------+
                                                         |
                                                         |
                                                         |
                                                         |
                                            +------------+---------------+
                                            |Use Configuration .respawnrc|
                                            +----------------------------+

