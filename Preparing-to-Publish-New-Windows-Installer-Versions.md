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
If you're just pushing out a bug fix on a version+channel that already has a Teamcity Configuration, you usually don't have to do anything except run the configuration. Teamcity will automatically increment the build number, compile, test, make full and delta nuget packages, push them to S3, and update the web site.

#Setting up a Teamcity Configuration to publish a new release

##Version Control
##Pinning Dependencies
##msbuild parameters
##Build Version