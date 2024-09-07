# Repo tool installation

[Repo](https://gerrit.googlesource.com/git-repo) is a tool that makes it easier to work with projects based on multiple git repositories, such as Pokytos. With repo tool, you can easily clone at once all repos that make up a Project and keep your local copy in sync with each of those git repositories every time there's a new change.

It is a python executable, so **make sure you have the latest Python version you can get in your system installed**, before you proceed to next steps.

**Download**
```
$ mkdir -p ~/tools/repo-tool/
$ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/tools/repo-tool/repo
$ chmod a+rx ~/tools/repo-tool/repo
```
**Install**
```
sudo cp ~/tools/repo-tool/repo /usr/local/bin/
```
**Check installation success**
```
# From any directory, should give you an output of a repo tool version (among other info)
$ repo --version
```

# Cloning Pokytos project
As mentioned earlier, Pokytos is based on multiple git repositories. In this step, we will use **repo** to clone the Pokytos [manifest](https://github.com/filhoDaMain/pokytos) file which defines all repos (and which branches too) that should also be cloned upon a **repo sync** command.

```
# Create a base directory where you would like to clone all Pokytos repositories
$ mkdir -p ~/dev/pokytos-yocto/ && cd ~/dev/pokytos-yocto

# Clone and pull changes from every repository
$ repo init -b nanbield -m default.xml -u https://github.com/filhoDaMain/pokytos.git
$ repo sync
```
After the last command, all Pokytos repos should be cloned and made available inside a directory called **pokytos**.

# Build an image
## Setup initial default configuration
Inside **pokytos** directory, after you have cloned and sync'ed the project.
```
# Inside ~/dev/pokytos-yocto/pokytos
$ source pokytos-env
```

## Tune target architecture
By default, the initial setup you have just done by sourcing **pokytos-env** sets up a configuration to build an image for a **qemuarm** (emulated) target.

To change to a different target architecture, update **MACHINE** variable in `build/conf/local.conf` file.
```
# Example, update configuration to build an image for a Raspberry PI 3 (32 bit) target
# (file: build/conf/local.conf)
MACHINE ??= "raspberrypi3"
```

## Build an Image
After you've selected the desire target architecture you are able to compile a bootable Pokytos Image with a Linux kernel.

Keep in mind, you always need to **source pokytos-env** every time you switch to a new shell.
```
$ bitbake pokytos-console-image
```
