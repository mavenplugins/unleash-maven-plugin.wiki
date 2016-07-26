Full Name
---------
com.itemis.maven.plugins:unleash-maven-plugin:1.0.0:perform


Description
-----------
Performs a Maven release build from your current working copy. This release can be seen as an atomic operation that will be rolled back in case of an error. There is no need to call any other goals to prepare the project for the release or cleanup the project afterwards.


Attributes
----------
* Requires a Maven project to be executed.
* Executes as an aggregator plugin.
* Requires to be executed in online mode.
* Is able to work in batch mode.
* Available since version: `1.0.0`



Default Workflow
----------------
As this plugin builds on the workflow-based processing model provided by the library [Maven CDI Plugin Utils](https://github.com/shillner/maven-cdi-plugin-utils) each Mojo implements its Goal by providing a default workflow for the orchestration of the involved processing Steps. Below is the default workflow for the Goal named unleash:perform.

```
storeScmRevision
checkProjectVersions
checkParentVersions
checkDependencies
checkPlugins
checkPluginDependencies
prepareVersions
checkAether
setReleaseVersions
addSpyPlugin
buildReleaseArtifacts
removeSpyPlugin
checkForScmChanges
tagScm
detectReleaseArtifacts
setDevVersion
installArtifacts
deployArtifacts
```


Parameters
----------

### Required Parameters
<table>
  <tr>
    <th>Name</th>
    <th>Name</th>
    <th>Name</th>
    <th>Name</th>
    <th>Name</th>
  </tr>
</table>

### Optional Parameters

| Name | Type | Default Value | User Property | Since | Description |
|------|:----:|:-------------:|:-------------:|:-----:|-------------|
| developmentVersion | `String` | `-` | `unleash.developmentVersion` | `1.0.0` | The global version to assign for the next development iteration. If this parameter is set and the release is performed on a multi-module project this development version will be assigned to all modules of the project. |