# OpenSwitch Snap Quickstart

This procedure will build an OpenSwitch snap, install it locally, and test it.

**NOTE WELL!** This procedure does not yet include FlexSwitch since FlexSwitch has not yet been ported to Snappy.

## Development Environment

The following procedures have been tested on a Ubuntu Xenial system with git-pbuilder.

Create a [Vagrant](https://www.vagrantup.com/) box using http://github.com/mabnhdev/opx-build-snap/blob/master/opxDevelUbuntu/Vagrantfile

## Build The OpenSwitch Debs

Snapcraft uses the OpenSwitch debs to build the snap.

    mkdir -p ~/opx
    cd ~/opx
    repo init -u http://github.com/mabnhdev/opx-manifest.git -b snap
    repo sync
    opx-build/scripts/opx_build all

## Build The 'dell-vm' Snap

    cd ~/opx/opx-build-snap
    ln -s snapcraft-dell-vm.yaml snapcraft.yaml
    snapcraft clean && snapcraft

## Install And Test the 'dell-vm' Snap.

    cd ~/opx/opx-build-snap
    sudo snap install --devmode --dangerous openswitch-dell-vm*.snap
    openswitch-dell-vm.test_opx

## Remove the Snap.

   sudo snap remove openswitch-dell-vm


