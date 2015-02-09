Building packages for Bloom is a semi-automated process. The packages itself can be built on the internal Jenkins server, but then need to be signed and uploaded manually.

There are currently two job on the internal Jenkins server that build Bloom packages:

* `Bloom_Packaging-Linux-all-3.0-release` builds the Version3.0 branch (package name: _bloom-desktop_)
* `Bloom_Packaging-Linux-all-master-release` builds the master branch (package name: _bloom-desktop-unstable_)

## Prerequisites

You'll need a login on the internal Jenkins, together with the permissions to trigger a build for the Bloom package jobs. You'll also need the permission to upload a package to llso or pso.

Download the [releasepackage](https://github.com/sillsdev/FwSupportTools/raw/develop/packaging/pbuilder/releasepackage) script as well as the [sample config file](https://github.com/sillsdev/FwSupportTools/raw/develop/packaging/pbuilder/releasepackage.config.sample). Rename the sample config file to `releasepackage.config` and insert the correct values.

## Check dependencies

Before starting a package build, check the dependencies on TC and make sure that the tags on the dependent jobs are at the correct build.

Check that we have current packages of Mono and Libgdiplus (and other dependent packages) at the desired destination (llso-experimental (nightly packages), llso (alpha packages), pso-experimental (beta packages), or pso (released packages)). If necessary create and tag these packages.

## Build package

Start a package build on the internal Jenkins by opening the build job page and clicking on "Build with Parameters". Usually you probably want to set the `PackageBuildKind` to `Release`.

## Mark the Jenkins build

## Sign package


## Tag source code
