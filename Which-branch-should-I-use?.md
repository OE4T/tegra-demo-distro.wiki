The tegra-demo-distro branch setup generally mirrors branches from https://github.com/OE4T/meta-tegra, however not every branch
supported in meta-tegra is also supported in tegra-demo-distro.  See [the meta-tegra wiki](https://github.com/OE4T/meta-tegra/wiki/Which-branch-should-I-use%3F) for information about which branches are supported. See also the [Yocto Project Releases](https://wiki.yoctoproject.org/wiki/Releases) wiki page for information about the core branches we are tracking.

Last update: 01 June 2024

# Currently Maintained Branches
Each branch listed below matches the setup of [meta-tegra master branch](https://github.com/OE4T/meta-tegra/wiki/Which-branch-should-I-use%3F), so refer to these branch descriptions for details about L4T versions and MACHINE types supported.

* **master** - never stable.  You probably don't want to use this one unless you know you want to work on the bleeding edge. L4T R36.3.0.
* **scarthgap** - Current stable (LTS) branch with support for all platforms supported in L4T R36.3.0.
* **scarthgap-l4t-r35.x** - Current stable (LTS) branch with support for all platforms supported in L4T R35.5.0.
* **kirkstone** - Current stable (LTS) branch with support for all platforms supported in L4T R35.5.0.
* **kirkstone-l4t-r32.7.x** - Current stable (LTS) branch with support for all platforms supported in L4T R32.7.4.

# Work in Progress
By definition, works in progress are not stable, and should not be used for production builds.
* **wip-l4t-r32.6.0-dp** - L4T R36.2/JetPack 6 Developer Preview

# Deprecated branches
The following branches are not recommended for new projects, and receive updates less frequently.

* **nanbield** - Current short-term stable branch with support for all platforms supported in L4T R35.4.1.
* **dunfell** - Current stable (LTS) branch with support for all platforms supported in L4T R32.7.4.

# Retired branches
The following branches are not recommended for new projects, and are no longer maintained.

* **mickledore** - Current short-term stable branch with support for all platforms supported in L4T R35.4.1.
* **langdale** - Has support for all platforms supported in L4T R35.2.1.
* **gatesgarth** - Has support for all platforms supported in L4T R32.4.4.
* **hardknott** - Has support for all platforms supported in L4T R32.5.x.
* **honister** - Has support for all platforms supported in L4T R32.6.1.
* **dunfell-l4t-r32.6.1** - Current stable branch (LTS) with support for all platforms supported in L4T R32.6.1.
* **dunfell-l4t-r32.5.0** - Current stable branch with support for all platforms supported in L4T R32.5.x.
* **dunfell-l4t-r32.4.3** - Current stable branch with support for all platforms supported in L4T R32.4.3.
