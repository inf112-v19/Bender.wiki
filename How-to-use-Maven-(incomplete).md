

## The build lifecycle
The build lifecycle in maven is a an ordered sequence of phases. When a phase is given, every phase up to and including the one given are executed. Theses are the most common phases:
* `validate`: validate the project is correct and all necessary information is available
* `compile`: compile the source code of the project
* `test`: run tests
* `package`: take the compiled code and package it in its distributable format, such as a JAR.
    * I have added some configuration such that this will create one jar file for the libgdx-app, server-app and the server-client-app
* `verify`: run any checks on results of integration tests to ensure quality criteria are met
* `install`: install the package into the local repository, for use as a dependency in other projects locally
* `deploy`: done in the build environment, copies the final package to the remote repository for sharing with other developers and projects (*not configured yet*)

Each of these phases can be run with `mvn` + `the phase` in the root directory of our repository.
### Sources
* https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html 