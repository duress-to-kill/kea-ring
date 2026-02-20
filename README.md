# KEA-RING
### _configuration profile management for kea-dhcp4_

`kea-ring` is a small python tool to help manage kea-dhcp4 configurations. Its main objective is to make handling changes to service configurations as painless as possible.
It's intended particularly to help in dealing with in-flux network environments, such as while attempting to deploy a highly-available redundant service to a previously single-host environment. However, it may be of some use in any case where a dhcp service may need the ability to switch between multiple service configurations cleanly with minimal downtime.

## Features

`kea-ring`'s core function is oriented around the idea of **configuration profiles**. Each profile is able to function as a drop-in alternative for `/etc/kea/kea-dhcp4.conf`. Profiles live in `/etc/kea/conf-profiles.d/` by default.

`kea-ring` operates modally, with multiple sub-commands for performing various tasks related to managing configuration profiles.

The `use` mode of operation is the most essential function of the tool. `use` allows the user to select a profile to activate, evaluate the configuration profile as a mustache template and render a parameterized output version, install the parameterized configuration, attempt to restart the service with the new running mode, and in the case that the service fails to start cleanly with the new configs, automatically revert back to the previous active profile, all in a single command.

In addition to the `use` mode, other simple modes of operation support copying, renaming, deleting, and editing profiles, and a few other useful chores.

### Usage
```
usage: kea-ring [-h] [-y | -j | -p] <MODE> ...

a tool for managing configuration profiles for kea-dhcp4-server

options:
  -h, --help                show this help message and exit
  -y, --output-yaml         format output as a yaml document
  -j, --output-json         format output as a json document
  -p, --output-pretty       format output in a human-friendly table format (this is the default behavior)

profile operation modes:
    <MODE>                  use 'kea-ring <MODE> --help' for detailed help text
    status                  show service status
    default                 mark a profile as the default, or show the current default
    use                     activate a profile
    list                    list available profiles
    edit                    open a profile in a text editor
    edit-parameters         open the parameters file in an editor
    rename                  rename an existing profile
    copy                    create a copy of an existing profile with a new name
    delete                  mark the existing profile as deleted
    file-paths              print all relevant filesystem paths containing files managed by this tool
    initialize-config-dir   set up expected structure in the config root
```

### Terminology and implementation

All of the operation modes offered by `kea-ring` will accept output format flags (`-y`, `-j`, and `-p`), however they don't do anything for modes that don't produce any text output.

`kea-ring` offers a "default profile" feature. If a default is marked, most modes that expect a profile name as a parameter will use the default profile if no name is provided. If no default is chosen, an error will be displayed instead when no name is specified.

`kea-ring` also offers a `delete` mode, which by default "soft-deletes" a named profile by moving it to a folder for deleted profiles. with a specific option to the `delete` mode, soft-deleted profiles can be restored to available status.

`kea-ring` provides for use of a single parameters file, which is expected to be a key-value map in yaml format. values in the parameters file are used to populate mustache template variables in config profiles when they are activated with the `use` mode.
Tt is provided to assist in use cases where multiple service instances may wish to share a single configuration template, or cases where multiple profiles reference a shared value that needs periodic updating.
For sites where parameterized configurations are not useful, this feature can simply be ignored, however an empty parameters file should be left present in `/etc/kea/` to avoid trouble with the tool.

The `initialize-config-dir` mode is intended to simplify the process of determining which file paths the tool expects to find and creating them to avoid crashes.
In most cases it should be safe to run on an existing configuration directory with live configs present within, however it is potentially destructive in some circumstances, so by default this mode will fail out rather than make changes if it detects a conflict.
Options specific to this mode can be used to force it to overwrite anything in the way, and also to generate a tar archive backup of the existing config directory before it makes any modifications, in case it breaks something inconvenient.
This mode is most useful to experiment with the first time `kea-ring` is run on a host, and likely won't be needed more than once. For users who are concerned about the potential for trouble (for example if your site's `/etc/kea` directory is uncommonly complicated), it may be preferable to use the `file-paths` mode and manually perform the short list of changes the tool expects based on this output.

### Dependencies and assumptions

`kea-ring` is intended for systemd-based environments with an available python3 runtime and core libraries. It has been developed and tested on Ubuntu 24.04, using the system python3 runtime and libraries. In particular it tries to manage the `kea-dhcp4-server.service` through dbus, and it will be of dubious value in non-systemd environments.

In addition to the standard core libraries, `kea-ring` also depends on `pystache` and `dbus`, however it will work with the available Ubuntu repo packages `python3-pystache` and `python3-dbus`, so setting up a virtualenv is optional for users on Ubuntu 24.04.

`kea-ring` tries to modify service configs in `/etc/kea/`, and system services, so it is assumed that anyone using it will have superuser privileges, or else be set up with specially-provisioned permissions that allow them to do these things.
