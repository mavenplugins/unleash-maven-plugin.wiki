What Is This Spy Plugin?
------------------------
The [Artifact Spy Plugin](https://github.com/mavenplugins/artifact-spy-plugin) (`com.itemis.maven.plugins:artifact-spy-plugin`) is a small plugin which only has the purpose of serializing all artifacts (paths and coordinates) that are produced by a Maven build run.

It is necessary to add this plugin to the build configuration of the project in order to determine all artifacts that shall later be installed and deployed. This allows the plugin to build the project without installing and deploying the artifacts at the same time but postpone these steps until the end of the release workflow. This is necessary to ensure full reversibility of the release process.

The spy plugin will no longer be part of the project configuration after the build has finished which ensures that the deployed artifacts do not contain any traces of this plugin.