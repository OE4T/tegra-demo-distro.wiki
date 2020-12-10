The tegra-demo-distro branch setup generally mirrors branches from https://github.com/OE4T/meta-tegra, however not every branch
supported in meta-tegra is also supported in tegra-demo-distro.  See [the meta-tegra wiki](https://github.com/OE4T/meta-tegra/wiki/Which-branch-should-I-use%3F) for information about which branches are supported.

# Currently Maintained Branches
Each branch listed below matches the setup of [meta-tegra master branch](https://github.com/OE4T/meta-tegra/wiki/Which-branch-should-I-use%3F), so refer to these branch descriptions for details about L4T versions and MACHINE types supported.

* **master** - never stable.  You probably don't want to use this one unless you know you want to work on the bleeding edge.
* **gatesgarth** - `tegrademo-mender` support is not yet complete or fully tested on this branch.  Use this branch for experimental Nano-2GB support.
* **dunfell-l4t-r32.4.3** - Current stable branch with support for all platforms with the exception of Nano-2GB.