Preparation For Release
-----------------------
Before you can build releases with the unleash-maven-plugin some things must be prepared:

1. Add the plugin to your project or any of its parents. It is sufficient to add the plugin to the plugin-management section of your project since we will later execute the goal manually rather than embedding it into the build lifecycle.
2. Add the SCM connection URL to your project. This connection tells the plugin from where the project has been checked out and where to commit to or create tags. Note that the connection URL must be prefixed with `scm:[scm-provider]:` which indicates the provider implementation to choose. The URL can be declared as the `connection` or `developerConnection`. If both are declared the developerConnection URL takes precedence over the connection URL.
3. Add the required SCM provider implementation as a dependency to the unleash-maven-plugin. This is required to put the SCM provider implementation for the SCM type indicated by the prefix of the connection URL onto the classpath to ensure the unleash plugin can find and load the required provider.

```xml
<project>
  ...
  <scm>
    <connection>scm:git:git://github.com/user/project.git</connection>
    <developerConnection>scm:git:https://github.com/user/project.git</developerConnection>
    <tag>HEAD</tag>
  </scm>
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
            <artifactId>unleash-scm-provider-git</artifactId>
            <version>1.0.0</version>
          </dependency>
          </dependencies>
        </plugin>
      </plugins>
    </pluginManagement>
  </build>
</project>
```