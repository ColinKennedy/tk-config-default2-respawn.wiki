## Standalone Software
For anyone who is familiar with Rez and Shotgun, most of the information given
here will be review. That said, one more guide can't hurt.

All of the Rez packages that Respawn comes with are tied to a Shotgun Engine.
But what about custom tools that you might want to create? How can we offer
those to artists? The answer is to use a Rez suite.

Rez suites is a convenient way to create wrapper scripts and expose commands to
the user. There's already a guide on how to
[create a suite](https://github.com/nerdvegas/rez/wiki/Suites) in Rez's
documentation which you can read. This guide will essentially over the same
information.


### Create Your Standalone Rez Package
Create a directory anywhere on your system. I'll call mine `~/standalone_rez_test`.

```bash
mkdir ~/standalone_rez_test
cd ~/standalone_rez_test
```

Next, create a folder in this package where we will put our package files. In
my case, I'm just going to create 1 Python file which will be used to confirm
that everything is working.

```bash
mkdir ~/standalone_rez_test/python
touch ~/standalone_rez_test/python/module_test.py
```

`~/standalone_rez_test/python/module_test.py`
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-

# IMPORT STANDARD LIBRARIES
import tempfile
import os


def main():
    print('Hello, World!')

    root = os.path.join(tempfile.gettempdir(), 'file.txt')

    with open(root, 'w') as file_:
        file_.write('Hello, World!')
```

If everything works, when we run `module_test.py`, we should have a new file
in our temporary directory called `file.txt`.

Now make a `package.py` file with the follow contents:


`~/standalone_rez_test/package.py`
```python
#!/usr/bin/env python

name = 'test'

version = '1.0.0'

description = ''

authors = ['Me']

build_command = "python {root}/rezbuild.py {install}"


tools = [
    'module_test',
]


def commands():
    alias('module_test', 'python -c "import module_test;module_test.main()"')
    env.PYTHONPATH.append('{root}/python')
```

The important bits of information is that

1. `env.PYTHONPATH.append` is used to make `module_test.py` importable.
2. We need a way to call `module_test.py`. One quick way which we use here is to run `alias`
3. Finally, for our Rez suite to "see" this command, we need to add it to the
   `package.py`'s `tools` attribute.


The last step for creating this package is to implement the `build_command`.
In this example, we need to create a file called `rezbuild.py`.

`~/standalone_rez_test/rezbuild.py`
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-

# IMPORT STANDARD LIBRARIES
import shutil
import sys
import os


def build(source_path, build_path, install_path, targets):
    python_directory = os.path.join(source_path, 'python')
    destination = os.path.join(install_path, 'python')

    if os.path.isdir(destination):
        shutil.rmtree(destination)

    shutil.copytree(python_directory, destination)


if __name__ == '__main__':
    build(
        source_path=os.environ['REZ_BUILD_SOURCE_PATH'],
        build_path=os.environ['REZ_BUILD_PATH'],
        install_path=os.environ['REZ_BUILD_INSTALL_PATH'],
        targets=sys.argv[1:],
    )
```

The file above will make it so that, any time we run `rez-build --install`
that the package's `python` folder (which has our module_test.py file) is
copied to the installation directory.


### Testing The Standalone Rez Package
Create a build of this package and then run `module_test`

```bash
cd ~/standalone_rez_test
rez-build --install
```

This will install the Rez package to `~/packages/test/1.0.0` or wherever you
have set your
[local_packages_path Rez variable](https://github.com/nerdvegas/rez/wiki/Configuring-Rez#local_packages_path) to.

Next, open the Rez environment and run the `module_test` alias.

```bash
rez-env test
module_test
```

You should see "Hello, World!" printed to your screen. Also, there should now
be a new file, `file.txt`, in your temporary directory.


### Creating A Standalone Rez Suite
As mentioned before, Rez has documentation on how to
[create a Rez suite](https://github.com/nerdvegas/rez/wiki/Suites). This
section will mostly be a duplicate of that information.

First, navigate to a directory where you want the suite to be installed. This
will probably be someplace on your network.

```bash
cd /my/network/location
```

Next, create a Rez suite in your current working directory and add your built
`test/1.0.0` Rez package into the suite,

```bash
rez-suite --create my_test_suite
rez-env test-1.0.0 --output test.rxt
rez-suite --add test.rxt --context test my_test_suite
```

When you run `/my/network/location/my_test_suite/bin/module_test`, it should
print "Hello, World!" and create that `file.txt` file again.

If all that works, now just add it to Shotgun.


### Adding Standalone Software To Shotgun
- In your Shotgun website, navigate to the "Software" Page.
- Press "+ Software" to add a new Software Entity
- Give the Software a "Softare Name". In my case, I will call it
  "Test Software 1.0.0"
- Give the Software a Group, if you want.
- Fill out the path to  `/my/network/location/my_test_suite/bin/module_test`
  for your OS. In my case, it is
  "Linux Path: /my/network/location/my_test_suite/bin/module_test"

![software_rez_package_screenshot_cropped2](https://user-images.githubusercontent.com/10103049/48316411-4d151700-e5b1-11e8-85ba-1fa879b82ee2.jpg)


Now just refresh your Shotgun Desktop and you should see your new Software
listed. We can confirm things are working if you can click on the "Test
Software" icon and the `file.txt` from earlier is created.


[Temporary Directory Locations by-OS](https://docs.python.org/2/library/tempfile.html#tempfile.tempdir)
For most people, you should be able to find the file here:

```yaml
Windows: C:\Temp\file.txt
Linux: /tmp/file.txt
```

If you delete `file.txt`, click on "Test Software" in Shotgun Desktop and the
file is re-created then congratulations, you created your first Rez package and
got it to run, using Shotgun.

As I mentioned before, nothing in this section is "Respawn-specific". These
steps should work regardless of whether or not you are sourcing a Respawn
Configuration.
