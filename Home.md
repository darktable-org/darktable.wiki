Welcome to the darktable wiki! It's currently in construction.

## Building darktable

For now, see : https://redmine.darktable.org/projects/darktable/wiki/Building_darktable_22
(to be migrated here and updated).

Before testing the development version, remember to keep frequent backups of the following files in your `~./config/darktable` directory:

* darktablerc
* data.db
* library.db

Errors during building are usually related to missing dependencies. If the compilation fails, take a look at the error message, and if it reports a missing dependency, search which package provides it in your distribution and install it. Then, build again and repeat until you have all your dependencies installed.

## Distribution-specific build instructions

See also: https://redmine.darktable.org/projects/darktable/wiki/Building_darktable_22

* [[Ubuntu 18.04|Build instructions for Ubuntu 18.04]]
* [[Fedora|Build instructions for Fedora]]

## Reporting bugs

When you report a bug, please remember developers are not magicians and are not in front of your desktop. The same error can have multiple causes, and dropping backtraces is usually not enough. To help us understand your problem remotely, please provide as many details as possible, like:

1. the backtrace generated, if possible,
2. the OS used, its version, the non-standard tweaks you might have done,
3. the hardware used: GPU, CPU, RAM
4. does your issue arise with or without OpenCL enabled, or both ?
5. what were you doing when the issue arised ?
6. if you backup and delete the `~./config/darktable` directory (meaning you reset it to default post-install state), does the issue reproduce ?

If you compile darktable from the git sources, ensure you recursively removed all the `build` local directory and the `/opt/darktable` install directory before building, because many bugs can come from merging or leftovers issues.

## Contributing

### Easy

Try building pull requests (in sandboxes, or backup your config files first — see above), and give feedback on them or report bugs. Build the master and report bugs or performance dropdowns.

### Medium

There are lots of rough corners in darktable regarding UI glitches (GTK, Cairo) and many bugs affect them. Also, usability and ergonomics could be improved. The darktable project can count on several scientists for the image processing parts, but lacks graphists and UI designers to help building clear interfaces.

### Hard

There is duplicated code in the software that could be factorized and put into libraries. Also, bugs are piling up faster than we can fix them, so any help is always welcome.

### New

See the [developer's guide](https://github.com/darktable-org/darktable/wiki/Developer's-guide) to begin hacking in darktable.

## Proposing features

While proposing new features, keep in mind that darktable:

* tries to stay compatible with its earlier versions, 
* does not have a full-time team of software engineers, 
* tries to stay fairly usable on limited hardware.

Consequently, new features that require the latest GPU monster to give usable performance are not likely to make it inside the core. That applies to most ground-breaking machine-learning features.

## Camera support

See [camera support guide](https://github.com/darktable-org/darktable/wiki/Camera-support)