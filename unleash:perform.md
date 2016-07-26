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
Whether the expected release artifacts are allowed in the local repository or not.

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
Whether to commit before creating the SCM tag or tag from the local working copy.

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
The installation directory of the Maven instance to use for building the release.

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

### tagNamePattern
The pattern for generating the name of the SCM tag.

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