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
TODO

## Externalizing .rezconfig
TODO
