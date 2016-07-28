Full Name
---------
`com.itemis.maven.plugins:unleash-maven-plugin:1.0.0:perform`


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


Required Parameters
-------------------
| Name | Type | Default Value | Description |
|------|:----:|:-------------:|-------------|
| [[allowLocalReleaseArtifacts|unleash:perform#allowlocalreleaseartifacts]] | `boolean` | `true` | Whether release artifacts are allowed in the local repository or not. |
| [[commitBeforeTagging|unleash:perform#commitbeforetagging]] | `boolean` | `false` | Whether to commit before creating the SCM tag or tag from the local working copy. |
| [[mavenHome|unleash:perform#mavenhome]] | `String` | `${maven.home}` | The installation directory of the Maven instance to use for building the release. |
| [[tagNamePattern|unleash:perform#tagnamepattern]] | `String` | `@{project.version}` | The pattern for generating the name of the SCM tag. |

### allowLocalReleaseArtifacts
This parameter specifies whether the release build tolerates release artifacts in the local repository or not. If the parameter value is set to `true` then the build will resume even if artifacts with the respective release version are present in the local repository. These artifacts will be overridden when the build installs the release artifacts into your local repository.

**Type:** `boolean`  
**Default Value:** `true`  
**User Property:** `unleash.allowLocalReleaseArtifacts`  
**Valid Since:** `1.0.0`  
**Valid Until:**   
**CDI Injection:**
```java
@Inject
@Named("allowLocalReleaseArtifacts")
private boolean allowLocalReleaseArtifacts;
```

### commitBeforeTagging
Set this parameter to `true` if your release build shall create an SCM commit on your current branch prior to create the SCM tag containing the release sources. The tag will then be created from that commit. If the parameter is set to `false` then the SCM tag will be created from your local working copy instead.  
Creating the tag from your local working copy has the advantage that incoming commits on the remote branch won't disturb the release build which is why this has been made the default behavior.

**Type:** `boolean`  
**Default Value:** `false`  
**User Property:** `unleash.commitBeforeTagging`  
**Valid Since:** `1.0.0`  
**Valid Until:**   
**CDI Injection:**
```java
@Inject
@Named("commitBeforeTagging")
private boolean commitBeforeTagging;
```

### mavenHome
The actual building of the project's release version happens in a separate Maven invocation. For this invocation the home directory of the Maven installation to be used for the release build must be specified. By default this variable is set to the same installation as used by the current build process.

**Type:** `java.lang.String`  
**Default Value:** `${maven.home}`  
**User Property:** `unleash.mavenHome`  
**Valid Since:** `1.0.0`  
**Valid Until:**   
**CDI Injection:**
```java
@Inject
@Named("maven.home")
private String mavenHome;
```

### tagNamePattern
The calculation of the SCM tag names can be influenced by a pattern to be used. The pattern supports some basic variable substitutions that are:  

| Variable | Replacement Value |
|----------|-------------------|
| @{project.groupId} | The groupId of the project that is built |
| @{project.artifactId} | The artifactId of the project that is built |
| @{project.version} | The version of the project that is built |

Examples (building com.example:test:1.0.0):  

| Pattern | Generated Tag Name |
|---------|--------------------|
| release-test | release-test |
| @{project.version} | 1.0.0 |
| @{project.artifactId}-@{project.version} | test-1.0.0 |
| release[@{project.groupId}:@{project.artifactId}:@{project.version}] | release[com.example:test:1.0.0] |

**Type:** `java.lang.String`  
**Default Value:** `@{project.version}`  
**User Property:** `unleash.tagNamePattern`  
**Valid Since:** `1.0.0`  
**Valid Until:**   
**CDI Injection:**
```java
@Inject
@Named("tagNamePattern")
private String tagNamePattern;
```


Optional Parameters
-------------------
| Name | Type | Default Value | Description |
|------|:----:|:-------------:|-------------|
| [[developmentVersion|unleash:perform#developmentversion]] | `String` | | The global version assigned for the preparation of the next development cycle. |
| [[profiles|unleash:perform#profiles]]| `List<String>` | | The profiles that shall be activated during release build. |
| [[releaseArgs|unleash:perform#releaseargs]] | `String` | | Additional arguments to be passed to the release build. |
| [[releaseVersion|unleash:perform#releaseversion]] | `String` | | The global release version for all modules. |
| [[scmMessagePrefix|unleash:perform#scmmessageprefix]] | `String` | `[unleash-maven-plugin]` | A prefix for SCM commit messages. |
| [[scmPassword|unleash:perform#scmpassword]] | `String` | | The password for modifying SCM access. |
| [[scmUsername|unleash:perform#scmusername]] | `String` | | The username for modifying SCM access. |

### developmentVersion
The global version assigned for the preparation of the next development cycle.

**Type:** `java.lang.String`  
**Default Value:**   
**User Property:** `unleash.developmentVersion`  
**Valid Since:** `1.0.0`  
**Valid Until:**   
**CDI Injection:**
```java
@Inject
@Named("developmentVersion")
private String developmentVersion;
```

### profiles
The profiles that shall be activated during release build.

**Type:** `java.util.List<java.lang.String>`  
**Default Value:**   
**User Property:** `unleash.profiles`  
**Valid Since:** `1.0.0`  
**Valid Until:**   
**CDI Injection:**
```java
@Inject
@Named("profiles")
private List<String> profiles;
```

### releaseArgs
Additional arguments to be passed to the release build.

**Type:** `java.lang.String`  
**Default Value:**   
**User Property:** `unleash.releaseArgs`  
**Valid Since:** `1.0.0`  
**Valid Until:**   
**CDI Injection:**
```java
@Inject
@Named("releaseArgs")
private String releaseArgs;
```

### releaseVersion
The global release version for all modules.

**Type:** `java.lang.String`  
**Default Value:**   
**User Property:** `unleash.releaseVersion`  
**Valid Since:** `1.0.0`  
**Valid Until:**   
**CDI Injection:**
```java
@Inject
@Named("releaseVersion")
private String releaseVersion;
```

### scmMessagePrefix
A prefix for SCM commit messages.

**Type:** `java.lang.String`  
**Default Value:** `[unleash-maven-plugin]` (since 1.0.2)  
**User Property:** `unleash.scmMessagePrefix`  
**Valid Since:** `1.0.0`  
**Valid Until:**   
**CDI Injection:**
```java
@Inject
@Named("scmMessagePrefix")
private String scmMessagePrefix;
```

### scmPassword
The password for modifying SCM access.

**Type:** `java.lang.String`  
**Default Value:**   
**User Property:** `unleash.scmPassword`  
**Valid Since:** `1.0.0`  
**Valid Until:**   
**CDI Injection:**
```java
@Inject
@Named("scmPassword")
private String scmPassword;
```

### scmUsername
The username for modifying SCM access.

**Type:** `java.lang.String`  
**Default Value:**   
**User Property:** `unleash.scmUsername`  
**Valid Since:** `1.0.0`  
**Valid Until:**   
**CDI Injection:**
```java
@Inject
@Named("scmUsername")
private String scmUsername;
```