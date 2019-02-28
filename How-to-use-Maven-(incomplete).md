This project uses maven, so you need the maven command line (`mvn`).
* `mvn compile`: this will compile all java-files and download/update new/existing dependencies. So, if you added a new dependency or pulled a branch with new dependencies, it's a good idea to run this command. Normally, intellij will do this for you.
* `mvn test`: run all tests in `src/test/java`
* `mvn install`: builds the project, creates jar files

## The build lifecycle
The build lifecycle in maven is a an ordered sequence of phases. When a phase is given, every phase up to and including the one given are executed. Theses are the most common phases:
* `validate`
* `compile`
* `test`
* `package`
* `integration-test`
* `verify`
* `install`
* `deploy`