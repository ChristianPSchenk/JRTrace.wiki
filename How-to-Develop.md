# Development Environment Set-Up

Currently JRTrace development is set-up manually. The following steps assume that you are familiar with Eclipse.

- Get a JDK from Oracle (minimum JDK 7)
- Get Eclipse Luna SR2 (for RCP and RAP developers)
- Run Eclipse
- Clone the Github JRTrace repository using the eGit Team menu
- Now the project will have a lot of errors. To fix these: get the tools.jar file from the lib directory of the JDK installation. Copy this file into the plugin de.schenk.toolsjar into the lib folder.
- Now clean the projects. Errors should be gone.

[Why is the manual step required: tools.jar belongs to the JDK which I don't want to distribute and which is not even included into the update sites. The plugin structure is set up such, that the tools.jar will be copied automatically into the JRTrace product during the first start. I'm aware that there are parameters to expose tools.jar on the bootclasspath, but this will require users of JRTrace to set these parameters and this is an additional step for tool users that can be avoided with this mechanism].

# Running Tests

All tests are part of the bundle de.schenk.jrtrace.service.test.

All functional tests are part of the "AllTests" test suite. Run this test suite as JUnit plugin test.
All heavy-load tests are part of the "HeavyLoadTests" test suite. Run this test suite as Junit plugin test.

Important: make sure to include all JRTrace plugins into the launch.

# How to Create the Update Site

- update the version number of all changes plugins
- update the version numbers of the features and include the updated plugins
- include the updated features into the site.xml update site.
- Build the update site.

- IMPORTANT: manually remove "tools.jar" from the updatesite using a standard zip tool before publishing it.


