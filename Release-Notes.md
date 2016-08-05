1.x
===
The first major release building on the [Maven CDI Plugin Utils library](https://github.com/shillner/maven-cdi-plugin-utils) which provides stuff like CDI-based dependency injection and workflow processing.

1.0.0
-----
This release provides the main release feature which is encapsuled in goal [[unleash:perform|unleash:perform]].

### 1.0.1

### 1.0.2
### 1.0.3


1.1.0
-----
Introduces the goal [[unleash:perform-tycho|unleash:perform tycho]] for performing Eclipse Tycho based releases. The main difference here is that the verison setting is not performed by internal processes but be the tycho implementations coming with the tycho-versions-plugin. This updates POM and MANIFEST versions in parallel.

**Unfortunately this build is broken!** Bug [14](https://github.com/shillner/maven-cdi-plugin-utils/issues/14) of the CDI base library was the cause that the goal [[unleash:perform|unleash:perform]] was not usable anymore after adding the second goal for tycho builds.

### 1.1.1
Upgraded the CDI base library which fixed bug [14](https://github.com/shillner/maven-cdi-plugin-utils/issues/14). Both goals behave now as expected.