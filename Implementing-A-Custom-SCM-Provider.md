The plugin doesn't come with any SCM provider implementations but such implementations can simply be added to the plugin by adding them to the plugin's classpath which means adding them to the plugin dependencies. Basic SCM implementations are f.i. the [SVN Provider](https://github.com/mavenplugins/unleash-scm-provider-svn) or the [Git Provider](https://github.com/mavenplugins/unleash-scm-provider-git).

If you require a provider for an other SCM you are free to implement another provider and add it to the plugin dependencies. The implementation is basically nothing more than implementing the interface `com.itemis.maven.plugins.unleash.scm.ScmProvider` and annotating the provider class with `com.itemis.maven.plugins.unleash.scm.annotations.ScmProviderType` for indicating the id of the SCM this provider can serve.

Assuming we'd like to implement a provider for the CVS SCM we'd have to do the following:

* Create a new project and add the scm-provider API to the classpath of the project. Using Maven you should add the following dependency (use the latest version):

```xml
<dependency>
  <groupId>com.itemis.maven.plugins</groupId>
  <artifactId>unleash-scm-provider-api</artifactId>
  <version>1.0.0</version>
</dependency>
```

* Create a class that implements the `ScmProvider` interface. Add the `ScmProviderType` annotation to your class and register it for the SCM with id `cvs`:

```java
import com.itemis.maven.plugins.unleash.scm.ScmProvider;
import com.itemis.maven.plugins.unleash.scm.annotations.ScmProviderType;

@ScmProviderType("cvs")
public class ScmProviderCVS implements ScmProvider {
  @Override
  public void initialize(File workingDirectory, Optional<Logger> logger, Optional<String> username,
      Optional<String> password) {
    ...
  }

  @Override
  public void close() {
    ...
  }

  // implement all further provider methods here!
  ...
}
```

* Build and package the jar and add it as a dependency to the unleash-maven-plugin which is enough for the plugin to detect the provider and register it for SCMs with id `cvs`:

```xml
<project>
  ...
  <build>
    <pluginManagement>
      <plugins>
        <plugin>
          <groupId>com.itemis.maven.plugins</groupId>
          <artifactId>unleash-maven-plugin</artifactId>
          <version>1.0.0</version>
          <dependencies>
            <dependency>
              <groupId>com.itemis.maven.plugins</groupId>
              <artifactId>scm-provider-cvs</artifactId>
              <version>0.1.0</version>
            </dependency>
          </dependencies>
        </plugin>
      </plugins>
    </pluginManagement>
  </build>
</project>
```

* Add the appropriate SCM connections strings to your Maven project so that the plugin can dispatch the SCM type by id. The connection Strings follow the default format starting with `scm:<provider-name>:` the full format is specified here: [Maven SCM URL Format](https://maven.apache.org/archives/maven-1.x/plugins/scm/scmurl.html)