## The build lifecycle
The build lifecycle in maven is a an ordered sequence of phases. When a phase is given, every phase up to and including the one given are executed. Theses are the most common phases:
* `validate`
* `compile`
* `test`
* `package`
* `integration-test`
* `verify`
* `install`: this will create runnable jar-files (it is important to keep resources in *src/main/resources* to include them in the jar
* `deploy`
* `mvn clean compile assembly:single`