The implementation of custom processing steps can be useful if you require a certain functionality which serves a special task that must be performed often in your projects. You can add the jar with your steps to the plugin dependencies and include it into your custom workflow.

This possibility is no special feature of the unleash-maven-plugin but is part of its underlying base library [Maven CDI Plugin Utils](https://github.com/shillner/maven-cdi-plugin-utils) which enables CDI-based dependency injection as well as the workflow-based processing model for Maven plugins. There are also Wiki pages that explain [Processing Steps](https://github.com/shillner/maven-cdi-plugin-utils/wiki/Processing-Steps) and the [Execution Context](https://github.com/shillner/maven-cdi-plugin-utils/wiki/The-Execution-Context) in detail. The following example implements a simple processing step that injects some basic data and processes some data retrieved from the execution context.

The Processing Step Implementation
----------------------------------
```java
package com.itemis.maven.plugins.unleash.steps.actions;

import javax.inject.Inject;

import org.apache.maven.plugin.MojoExecutionException;
import org.apache.maven.plugin.MojoFailureException;
import org.apache.maven.project.MavenProject;

import com.itemis.maven.plugins.cdi.CDIMojoProcessingStep;
import com.itemis.maven.plugins.cdi.ExecutionContext;
import com.itemis.maven.plugins.cdi.annotations.ProcessingStep;
import com.itemis.maven.plugins.cdi.annotations.RollbackOnError;
import com.itemis.maven.plugins.cdi.logging.Logger;

@ProcessingStep(id = "sample", description = "A sample step that only prints out some data.")
public class SampleStep implements CDIMojoProcessingStep {
  @Inject
  private MavenProject project;
  @Inject
  private Logger log;

  private int state;

  @Override
  public void execute(ExecutionContext context) throws MojoExecutionException, MojoFailureException {
    this.log.info("This is the current project: " + this.project.getGroupId() + ':' + this.project.getArtifactId() + ':'
        + this.project.getVersion());

    if (context.hasUnmappedData()) {
      this.log.info("This step has unmapped execution data!");
      for (String date : context.getUnmappedData()) {
        this.log.debug("\t" + date);
      }
    }

    if (context.hasMappedData()) {
      this.log.info("This step has mapped execution data!");
      for (String key : context.getMappedDataKeys()) {
        this.log.debug("\t" + key + '=' + context.getMappedDate(key));
      }
    }

    // put something in the state for later rollback
    this.state = 42;
  }

  @RollbackOnError
  public void rollback(ExecutionContext context, Throwable t) {
    this.log.info("Rolling back sample step for project: " + this.project.getGroupId() + ':'
        + this.project.getArtifactId() + ':' + this.project.getVersion());

    this.log.info("Internal state is: " + this.state);

    if (context.hasUnmappedRollbackData()) {
      this.log.info("This step has unmapped rollback data!");
      for (String date : context.getUnmappedRollbackData()) {
        this.log.debug("\t" + date);
      }
    }

    if (context.hasMappedRollbackData()) {
      this.log.info("This step has mapped rollback data!");
      for (String key : context.getMappedRollbackDataKeys()) {
        this.log.debug("\t" + key + '=' + context.getMappedRollbackDate(key));
      }
    }
  }
}
```

Although this implementation should be pretty self-explanatory here are some basic notes about it:
* The step must implement the interface `CDIMojoProcessingStep` and must carry the annotation `ProcessingStep` providing at least the id of the step.
* You can use CDI injection to inject data into your step that is provided by the plugin but be careful since this this can restrict the portability of your step massively as different plugins and even different goals produce different data for injection. In order to stay generic you should only inject data produced by the CDI base library and use dynamic data provided by the execution context.
* The step may keep state collected during the regular processing phase. This state can later be used if a rollback is necessary.
* The execution of the step prints out all dynamic data provided by the execution context, mapped and unmapped data. For more information please refer to the [Execution Context](https://github.com/shillner/maven-cdi-plugin-utils/wiki/The-Execution-Context) Wiki page of the base plugin.
* The step also provides a rollback method which is triggered automatically if en exception is caught and the step has already been processed. There it prints all data specific to the rollback logic. Rollback methods can be customized to be triggered only under certain conditions. More about rollback is available [here](https://github.com/shillner/maven-cdi-plugin-utils/wiki/Processing-Steps#rollback-of-processing-steps).