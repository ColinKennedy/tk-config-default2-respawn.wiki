## What is Respawn?

Respawn is a Python tool which aims to make the 
[package manager, Rez](https://github.com/nerdvegas/rez) and 
the [Autodesk-backed pipeline configuration platform, Shotgun](https://www.shotgunsoftware.com/)
work together.

Rez is essentially is a pool of packages that can be installed and ran on the
user's machine. Shotgun provides developers simple mechanisms to decide which
of those packages should run on a project or user account. However, the two
tools don't know how to communicate with one another and setup can be
difficult across multiple OSes. Respawn bridges the gap between the two
ecosystems with a single, simple interface.


Note:

	From here on out the guide, to keep paths concise, `/path/to/where/you/cloned/tk-config-default2-respawn` will be referred to as `{tk-config-default2-respawn}`
