#Channels and Version Numbers
Bloom's version numbers are major.minor.build.  This doesn't have an api, it isn't a library, so we don't stick to a semver way of numbering.

The major.minor part needs to be updated in the build/build.proj file. 

The build number comes from one of the several Teamcity configurations that build and publish installers:
* SHRP (SIL-LEAD) releases start with 2000
* Alpha builds start with 1000
* Beta builds start with 100
* Release builds start with 0

This helps us identify the channel when looking at analytics. If we see 3.2.112, we know that was a beta version.

#Publishing a new build of an existing version
If you're just pushing out a bug fix on a version+channel that already has a Teamcity Configuration, you usually don't have to do anything except run the configuration. Teamcity will automatically increment the build number, compile, test, make full and delta nuget packages, push them to S3, and update the web site. However, you should check the dependencies: if for example you want to push out a fix that was made in libpalaso, you may need to move the "bloom-x.y" tag on the libpalaso build configuration in order to get it into the new build.

#Setting up a Teamcity Configuration to publish a new release
Usually, we just reuse the TeamCity build configuration that we used for the previous Stable Release.

## Build Counter
Reset it to 0

##Version Control
Detach the existing VCS root, which is pointing at the previous stable version. Then attach to the existing VCS root that points to the existing beta, which you are now promoting to stable.

When it comes time to make a new Stable Release build, we already have a branch for that release. Note that we typically elevate the existing alpha to beta at the same time. Since our betas have labeled branches (while alphas come off of master), we often introduce a new branch for the beta at this point.

##Pinning Dependencies
At the point that we go stable, if we haven't already pinned dependencies for this branch, we need to do it now. Having everything pinned allows us to push out hot fixes later  without worrying which dependencies might have changed.

Note: This doesn't protect us from getting newer versions of dependencies that come in from Nuget.

We don't use the "pin" feature exactly, as that isn't specific to Bloom or to a specific version of Bloom. Instead, we add a tag to each dependency that has "bloom-x.y" where x and y are the version number:

![](http://i.imgur.com/1nJa65h.png)

##msbuild parameters

If you're reusing an existing Stable Release Publish TC Configuration, the msbuild parameters are already correct. They should be:

    /property:BuildConfigurationID=Bloom_ReleasePublish
    /property:channel=""

##Build Version

Check the build/build.csproj file and ensure that the version number is set correctly:

    <CreateProperty Value="3.3.$(BuildCounter)">
