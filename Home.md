The Unleash Maven Plugin is an alternative to the Maven Release Plugin. It implements and provides a more flexible and reliable approach for building Maven releases than the standard plugin.


Available Goals
---------------
* **[[unleash:perform|unleash-perform-goals#unleashperform]]** - 🚀 Enhanced by **3.3.0**  
  Performs the Maven release from your working copy. No further preparation or cleanup is necessary. Automatically rolls back failed releases.
* **[[unleash:perform-tycho|unleash-perform-goals#unleashperform-tycho]]** - 🚀 Enhanced by **3.3.0**  
  Performs the Maven release from your working copy with special version updates using Eclipse Tycho features. No further preparation or cleanup is necessary. Automatically rolls back failed releases.
* **[[unleash:releaseVersion|unleash-releaseVersion]]** - :new: since **3.1.0**  
  Print the release version calculated for this project by `MavenVersionUtil.calculateReleaseVersion(String currentVersion)`
* **[[unleash:nextSnapshotVersion|unleash-nextSnapshotVersion]]** - :new: since **3.1.0**  
  Print the next development version calculated for this project by `MavenVersionUtil.calculateNextSnapshotVersion(String currentVersion, VersionUpgradeStrategy)`
