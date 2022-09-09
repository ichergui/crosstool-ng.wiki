## Building crosstool-ng

```
$ export WORKSPACE="$HOME/workspace"
$ mkdir -p $WORKSPACE $WORKSPACE/crosstool-ng-bin
$ cd $WORKSPACE
$ git clone https://github.com/ichergui/crosstool-ng.git -b wip-oe4t-toolchain
$ cd crosstool-ng
$ ./bootstrap
$ ./configure --prefix="$WORKSPACE"/crosstool-ng-bin
$ make -j$(nproc)
$ make install
```

* add `crosstool-ng-bin` directory into the variable PATH

```
$ export PATH="$PATH:$WORKSPACE/crosstool-ng-bin/bin"
```

* try to run `ct-ng`

```
$ ct-ng help
```

# Building ARM 64bits toolchain for tegra

```
# directory for storing toolchains
$ mkdir -p $WORKSPACE/toolchains
# directory for storing download artifacts
$ mkdir -p $WORKSPACE/src
$ export CT_PREFIX="$WORKSPACE/toolchains"
```

```
# workspace for building tegra toolchain
$ mkdir -p $WORKSPACE/toolchain_oe4t
$ cd $WORKSPACE/toolchain_oe4t

# check available toolchains
$ ct-ng list-samples

# initialize config
$ ct-ng aarch64-oe4t-linux-gnu

# run menuconfig in order to adjust configuration
$ ct-ng menuconfig

# In menuconfig:
# Navigate to "Paths and misc options"
# Change "${HOME}/src" to "${WORKSPACE}/src" for "Local tarballs directory"
# Navigate to "Operating system"
# Change "Version of linux" to 5.10.134
# Navigate to "Toolchain options"
# Check "Build Static Toolchain"

# start building
$ ct-ng build

```