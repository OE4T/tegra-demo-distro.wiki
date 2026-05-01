The tegra-demo-distro branch setup generally mirrors branches from https://github.com/OE4T/meta-tegra, however not every branch
supported in meta-tegra is also supported in tegra-demo-distro.  See [the meta-tegra documentation](https://oe4t.github.io/master/Which-branch-should-I-use.html) for information about which branches are supported. See also the [Yocto Project Releases](https://www.yoctoproject.org/development/releases/) page for information about the core branches we are tracking.

Last update: 01 May 2026

# Currently Maintained Branches
Refer to the branch descriptions in [here](https://oe4t.github.io/master/Which-branch-should-I-use.html) for details about L4T versions and MACHINE types supported.

* **master** - never stable.  You probably don't want to use this one unless you know you want to work on the bleeding edge. L4T R36.5.0, but using the linux-yocto kernel instead of the default kernel that comes with L4T.
* **master-l4t-r38.4.x** - never stable.  You probably don't want to use this one unless you know you want to work on the bleeding edge. L4T R38.4.0, supports Jetson AGX Thor hardware only.
* **wrynose** - Pending stable (LTS) branch. L4T R36.5.
* **whinlatter** - Current stable (non-LTS) branch. L4T R36.4.4.
* **scarthgap** - Current stable (LTS) branch with support for all platforms supported in L4T R36.4.4.
* **scarthgap-l4t-r35.x** - Current stable (LTS) branch with support for all platforms supported in L4T R35.6.2.
* **kirkstone** - Current stable (LTS) branch with support for all platforms supported in L4T R35.6.2.
* **kirkstone-l4t-r32.7.x** - Current stable (LTS) branch with support for all platforms supported in L4T R32.7.6.

# Deprecated branches
Branches that will be retired soon, but still get some maintenance:

* **master-l4t-r38.2.x** - Users should migrate to the `master-l4t-r38.4.x` branch. L4T R38.2.2, supports Jetson AGX Thor hardware only.

# Work in Progress
Branches beginning with `wip-` are works in progress and are not stable. They should not be used for production builds.

# Retired branches
The following branches are not recommended for new projects, and are no longer maintained.

* **walnascar** - Former stable (non-LTS) branch. L4T R36.4.3.
* **styhead** - Former stable (non-LTS) branch. L4T R36.4.0.
* **nanbield** - Has support for all platforms supported in L4T R35.4.1.
* **mickledore** - Has support for all platforms supported in L4T R35.4.1.
* **langdale** - Has support for all platforms supported in L4T R35.2.1.
* **gatesgarth** - Has support for all platforms supported in L4T R32.4.4.
* **hardknott** - Has support for all platforms supported in L4T R32.5.x.
* **honister** - Has support for all platforms supported in L4T R32.6.1.
* **dunfell-l4t-r32.6.1** - Former stable branch (LTS) with support for all platforms supported in L4T R32.6.1.
* **dunfell-l4t-r32.5.0** - Former stable branch with support for all platforms supported in L4T R32.5.x.
* **dunfell-l4t-r32.4.3** - Former stable branch with support for all platforms supported in L4T R32.4.3.
* **dunfell** - Former stable (LTS) branch with support for all platforms supported in L4T R32.7.4.
