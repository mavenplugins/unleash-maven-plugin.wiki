1.0.0
=====
The first major release building on the [Maven CDI Plugin Utils library](https://github.com/shillner/maven-cdi-plugin-utils) which provides stuff like CDI-based dependency injection and workflow processing.

This release provides the main release feature which is encapsuled in goal [[unleash:perform|unleash:perform]].

### 1.0.1
* CDI base library upgrade due to a bugfix (workflow serialization)
* Bugfix for dependency version checks (affects multi-module projects only)

### 1.0.2
* Changed the default value of the parameter `scmMessagePrefix` from empty String to `[unleash-maven-plugin]`

### 1.0.3
* This release has been made accidentially and does not differ from 1.1.0.


1.1.0
-----
Introduces the goal [[unleash:perform-tycho|unleash:perform tycho]] for performing Eclipse Tycho based releases (issue [29](https://github.com/shillner/unleash-maven-plugin/issues/29)). The main difference here is that the verison setting is not performed by internal processes but be the tycho implementations coming with the tycho-versions-plugin. This updates POM and MANIFEST versions in parallel.

**Unfortunately this build is broken!** Bug [14](https://github.com/shillner/maven-cdi-plugin-utils/issues/14) of the CDI base library was the cause that the goal [[unleash:perform|unleash:perform]] was not usable anymore after adding the second goal for tycho builds.

### 1.1.1
* Upgraded the CDI base library which fixed bug [14](https://github.com/shillner/maven-cdi-plugin-utils/issues/14). Both goals behave now as expected.

### 1.1.2
* Bugfix for Maven invocation when building the release. There was an NPE when release build returns with an exit code and no exception has been thrown.


1.2.0
-----
Extension of the SCM provider API with a history feature. It is now possible to request the commit history of the repository and apply some filters to it such as revision ranges or message filters.

### 1.2.1
* changed some logging output ([Issue #34](https://github.com/shillner/unleash-maven-plugin/issues/34))
* Fixed [Bug #35](https://github.com/shillner/unleash-maven-plugin/issues/35) which caused the dependency check to fail if a module of a multi-module project referenced another module of the same project using `${project.version}` and classifiers.
* Extension of the SCM provider API with a diff feature ([Issue #33](https://github.com/shillner/unleash-maven-plugin/issues/33)). this feature should only be available from version 1.3.0 but has accidentially been merged previously.


2.0.0
=====
New major release due to an a break in the SCM provider API. Providers are now initialized in a different way.
* [#31](https://github.com/shillner/unleash-maven-plugin/issues/31): The build step that performs the actual release build got a fix that it now can use the configured global and user settings.
* [#32](https://github.com/shillner/unleash-maven-plugin/issues/32): Reworked the parameter resolution for tag name patterns and the base plugin also applies this strategy now for processing step execution context data. It is now possible to use any variable reference in those parameters that is supported by maven. Format is `@{...}` instead of `${...}`.
* [#36](https://github.com/shillner/unleash-maven-plugin/issues/36): Basic support for SSH-based SCM connectors. Public key authentication is supported throug the passphrase parameter. The corresponding SCM provider implementations must implement SSH support. This is the current status:
  * [unleash-scm-provider-svn](https://github.com/shillner/unleash-scm-provider-svn) (2.0.0): There is currently no support for SSH-based connections!
  * [unleash-scm-provider-git](https://github.com/shillner/unleash-scm-provider-git) (2.0.0): Supports SSH-based connections in the following ways
    * On Unix-based systems SSH Agents are supported.
    * On Windows the usage of Pageant is supported.
    * If the passphrase parameter of the Mojo is set, the specified passphrase has precedence over the usage of the agent.