# Related files

Some extra files are installed in the system to aid with the packaging operations.

Specifically, UnixPackage stores a preferences file within the local user's folder, which is read and updated at every run of the application to persist the data input in previous sessions for future use.

Also, when the UnixPackage is installed in the system, it places a number of files to provide easy access to the library and its documentation.

## Running the tool

When running the JAR, it saves and reads the data input by the user in the `~/.upkg/upkg.properties` file. The structure and contents will be similar to the following:

```
PACKAGE_SHORT_DESCRIPTION=Package that does fancy stuff
PACKAGE_CLASS=Arch-Independent
PACKAGE_TYPE=DEB
MAINTAINER_EMAIL=jane@do.e
PACKAGE_SOURCE_INSTALL_PAIRS=
MAINTAINER_NAME=Jane Doe
PACKAGE_VERSION=0.1-1
PACKAGE_PRIORITY=required
PACKAGE_DESCRIPTION=The package operates on qubits for some fancy reason
PACKAGE_NAME=fancypackage
BUNDLE_MODE=Manual
PACKAGE_SIGN=false
PACKAGE_LICENCE=Artistic
PACKAGE_SECTION=admin
BATCH_MODE=false
```

## Installing the package

Upon installation of the package, and independently of the package type (**DEB** or **RPM**), the following files will be installed on the system:

* JAR file to run, located at `/usr/lib/unixpackage`
* SHELL scripts to run the JAR, located at `usr/sbin/unixpackage` and `/usr/sbin/upkg`
* MAN page to check arguments and other info, located at `/usr/share/man/man8`