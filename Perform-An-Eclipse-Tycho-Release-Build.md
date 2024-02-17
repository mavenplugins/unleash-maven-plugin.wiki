The Eclipse Tycho-based release build is very similar to the standard release build and can be triggered by calling

`mvn unleash:perform-tycho`

This triggers the goal [perform-tycho](https://github.com/mavenplugins/unleash-maven-plugin/wiki/unleash%3Aperform-tycho) which has a slightly different workflow than the one of the [perform](https://github.com/mavenplugins/unleash-maven-plugin/wiki/unleash%3Aperform#default-workflow) goal.


What Is Different
-----------------
The whole project requirements are equal but instead of updating the module versions in the POMs only this goal replaces both steps for version upgrading by respective tycho-based steps:

```
storeScmRevision
checkProjectVersions
checkParentVersions
checkDependencies
checkPlugins
checkPluginDependencies
prepareVersions
checkAether
setReleaseVersionsTycho
addSpyPlugin
buildReleaseArtifacts
removeSpyPlugin
checkForScmChanges
tagScm
detectReleaseArtifacts
setDevVersionTycho
installArtifacts
deployArtifacts
```

These steps use the sources of the [tycho-versions-plugin](https://eclipse.org/tycho/sitedocs/tycho-release/tycho-versions-plugin/plugin-info.html) to integrate the functionality of [tycho-versions:set-version](https://eclipse.org/tycho/sitedocs/tycho-release/tycho-versions-plugin/set-version-mojo.html) directly into the release build. This updates not only the POM versions but also the versions set in the MANIFEST.MF files and references to them such as feature descriptors.


The Benefit
-----------
This goal adapts the Maven release feature to Tycho-based builds without the necessarity of performing manual steps for version incrementation. This provides real relase functionality for Maven-based Eclipse builds!