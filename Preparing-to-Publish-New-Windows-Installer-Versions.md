# Channels and Version Numbers
There are normally 5 versions of Bloom active at any one time: Release, ReleaseInternal, Beta, BetaInternal, and Alpha. Non-master/alpha versions live on branches named after their version number; the branch names do not reflect the state they are in. E.g. Bloom 3.5, branch name "Version3.5", can go from beta to release without any changes in the source repository at all; the graduation from beta to release happens by virtue of changes in TeamCity, primarily a parameter called channel. That change affects things like the installer name, where it shows up on the download page, and what update channel it is on (more below on channels). The alpha version is just the master branch. It and internal channels are built continuously; testers get updates about 25 minutes after a fix/feature branch is merged.

Bloom's version numbers are major.minor.build.  Bloom doesn't have an api, it isn't a library, so we don't stick to a semver way of numbering.

The major.minor part needs to be updated in the build/Bloom.proj file and src/BloomExe/Properties/AssemblyInfo.cs. 

The build number comes from one of the several Teamcity configurations that build and publish installers:
* ~SHRP (SIL-LEAD) and REACH releases start with 2000~
* Alpha builds start with 1000
* BetaInternal builds start with 3000
* Beta builds start with 100
* ReleaseInternal builds start with 500
* Release builds start with 0

Obsolete, shorter-lived channels:
* ~Geckofx60 builds start with 5000~
* ~CS (Complex Script) builds start with 6000~
* ~CSInternal builds start with 7000~
* ~CSBetaInternal builds start with 8000~

This helps us identify the channel when looking at bug reports and analytics. If we see 3.2.112, we know that was a beta version.

# Publishing a new build of an existing version
If you're just pushing out a bug fix on a version+channel that already has a Teamcity Configuration, you usually don't have to do anything except run the configuration. Teamcity will automatically increment the build number, compile, test, make full and delta nuget packages, push them to S3, and update the web site. However, you may need to check the dependencies: if, for example, you want to push out a fix that was made in libpalaso, you may need to move the "bloom-x.y" tag on the libpalaso build configuration in order to get it into the new build.

# Setting up a Teamcity Configuration to publish a new release
When we do a new release, we need to promote the alpha and beta:

beta on VersionX.Y --> release still on VersionX.Y branch
alpha on master --> beta on VersionX.Y+1 branch

To do this, we have (as of this writing) three TeamCity configurations that need attention:

### Continuous 

This configuration only needs its build counter reset to 1000. It will start emitting builds with the new versinon number by virtue of an update Bloom.proj commit. (Make sure you change the version number in build/Bloom.proj and src/BloomExe/Properties/AssemblyInfo.cs and commit before you do this!)

### Release Publish 

All it needs is what the previous beta had, plus:
* build number reset to 0
* channel property argument to msbuild set to "" (That's a literal pair of empty quotes, /property:channel="".)

### BetaInternal and Beta Publish
This is the one that takes time:
* same build steps and dependencies as Continuous 
* appropriate starting build numbers (e.g. 100 or 200)
* appropriate channel property argument to msbuild (e.g. "beta" or "betaInternal")
* every dependency tagged with a new tag, so that dependency changes will be ignored unless we explicitly include them
* pointing at the new version branch

There are three approaches you might follow to make the needed configurations. One approach would be to start from scratch and make the TeamCity configurations you need. That'd be error prone and waste of time. A second approach is to take the existing configuration of the same channel, and modify it for the new channel. The downside of this is that if the build steps have changed in the version you are promoting from alpha to beta, or beta to release, you'll need to copy those in on by one. That's error prone.

The third approach is to promote the configurations. Start by taking the current "beta publish" and renaming it "release publish", and changing the channel argument to msbuild. Next, make a copy of continuous, name it "beta internal X.Y", and then make the needed changes. Once that builds and you're happy with the results, copy it to "beta publish X.Y" and change the channel argument to msbuild.

# Notes on various steps

## Build Counter
This is on the first screen of configuration setup.

## Pinning Dependencies
Normally, we do our pinning when a version goes beta. If we haven't already pinned dependencies and are going release, then we need to do it now. Having everything pinned allows us to push out hot fixes later  without worrying which dependencies might have changed.

Note: This doesn't protect us from getting newer versions of dependencies that come in from Nuget.

We don't use the "pin" feature exactly, as that isn't specific to Bloom or to a specific version of Bloom. Instead, we add a tag to each dependency that has "bloom-x.y" where x and y are the version number:

![](http://i.imgur.com/1nJa65h.png)

Adding a tag is sufficient to prevent a build from being deleted by automatic cleanup, as long as the project (and its parents) don't override the cleanup rule specified in the root of our TeamCity Projects tree, "Prevent dependency artifacts cleanup"

## Parameters

### Configuration Parameters
Used to create the ReleaseNotes.md and version json (latest.%channel%.json) for the published channels (Release, Beta, Alpha). These files are published to S3 bucket version.bloomlibrary.org and consumed by bloomlibrary.org.
- channel 
  - unfortunately duplicated in System Properties -- see below 
  - ...but with an important difference: here, Release must be "Release". Below, Release must be <empty>.
  - This one is used as a label and filename fragment.
- major
  - major version number, unfortunately duplicated in files and needs changing when, for example, the default build gets promoted
- minor
  - minor version number, unfortunately duplicated in files and needs changing when, for example, the default build gets promoted

### System Properties

- system.channel
  - Used by the Squirrel installer system.
  - Important! Release must be <empty>. Thus program and file names are "Bloom" rather than "BloomRelease".
  - Other channels have their names, e.g. "Alpha".
- system.SharedBuildDir
  - The shared directory on the build agents where all agents can access the same installer and delta files from a common place.
  - Default in Bloom.proj is "Z:" but current builds set it to "\\10.1.1.11\BuildShare" which proved to be more stable.

## Build Version

Once you've added a VersionX.X branch for the new beta, make sure to commit to master an updated build/Bloom.proj and AssemblyInfo.cs for the next version.

build/Bloom.proj:

	<CreateProperty Value="5.2.$(BuildCounter)">
	  <Output PropertyName="Version" TaskParameter="Value"/>
	</CreateProperty>

BloomExe/Properties/AssemblyInfo.cs:

	[assembly: AssemblyVersion("5.2.000.0")]
	[assembly: AssemblyFileVersion("5.2.000.0")]
	[assembly: AssemblyInformationalVersion("5.2.000.0")]

## Summary: new Beta Internal, Sept 2021
Here is the full series of steps JohnT and Andrew did as we are ready to start the test plan for 5.1 and need 5.1 BetaInternal to test:
1. Create the 5.1 branch from master and push it.
1. Update TC master branch config to set build number to 1000.
1. Update TC master branch config build parameters to set minor version number to "2".
1. Update master to know that it is now 5.2, and push that. Change in two places...check previous similar update or Bloom.proj and AssemblyInfo.cs.
1. Pause the TC Bloom5.0-BetaInternal-Continuous build. (If anything more gets pushed to 5.0, we don't want it on the Beta Internal channel.)
1. Create the TC build Bloom-5.1-BetaInternal-Continuous by copying default continuous. Set build counter to 3000.
1. Pause the new config for now.
1. Make a new version control that pulls from the 5.1 branch and install it in the new config. (Change the existing one, when you save it will ask about making a copy, say yes.)
1. Remove artifact paths from general settings and update description.
1. Under build steps, change yarn step to not upgrade b-p and comical.
1. Remove build steps for publishing version file and release notes.
1. Make a 5.1 tag for each dependency and set the new config to get that version of each
1. Under parameters, change "minor" from 0 to 1. (Check, should already be right after copying default continuous.)
1. Also under parameters, change channel to BetaInternal (in two different parameters... one of them may not need to exist).
1. Remove all triggers except VCS and Help.
1. Compare side by side with old Beta internal, make sure all diffs are intentional.
1. Unpause 5.1.
1. Archive 5.0 BetaInternal (move it to the Bloom/Retirement project).
1. Update getDependencies-windows.sh on Version5.1 branch.

And a little later, we realized that we missed an important step in the release process which is only tangentially related to TeamCity:
- Alpha builds on TeamCity always get the latest npm dependencies (bloom-player and comicaljs).
- All other builds only get whatever is in the yarn.lock file.
- So when moving a version from alpha to beta{internal}, it is important to make sure the yarn.lock has the desired version of the dependencies.
