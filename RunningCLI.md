# Running in CLI mode

To use the application as a CLI, a JAR file can be run and adequate parameters can be provided.

## Debian

An example of the script to be used on Debian-based distributions can be found in [README-debian.md](https://github.com/CarolinaFernandez/unixpackage/blob/development/README-debian.md).

Some parameters have a specific format or value that must much the expected by the type of package. These are the package [name](https://www.debian.org/doc/debian-policy/ch-controlfields.html#s-f-Source), [version](https://www.debian.org/doc/debian-policy/ch-controlfields.html#s-f-Version), [license](https://www.debian.org/doc/packaging-manuals/copyright-format/1.0/#license-specification), [section](https://www.debian.org/doc/debian-policy/ch-archive.html#s-subsections) and [architecture](https://www.debian.org/doc/debian-policy/ch-controlfields.html#s-f-Architecture) fields. Some others, not described in the example, would be the [priority](https://www.debian.org/doc/debian-policy/ch-archive.html#s-priorities).

## Fedora

An example of the script to be used on Fedora-based distributions can be found in [README-fedora.md](https://github.com/CarolinaFernandez/unixpackage/blob/development/README-fedora.md).

In a similar fashion, some parameters have a specific format or value that must much the expected by the type of package. For instance, the [version](https://docs.fedoraproject.org/ro/Fedora_Draft_Documentation/0.1/html/RPM_Guide/ch-specfile-syntax.html#id654084), [license](https://fedoraproject.org/wiki/Licensing:Main?rd=Licensing#Good_Licenses), [group](https://fedoraproject.org/wiki/RPMGroups) and [architecture](https://docs.fedoraproject.org/ro/Fedora_Draft_Documentation/0.1/html/RPM_Guide/ch01s03.html) fields differ.