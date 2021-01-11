## Presentation

* Can be used as Build Tool for many languages: https://gradle.org/guides/#getting-started
* Creating custom task / scripts with Groovy / Kotlin is very easy to use & very powerful
* Running Tasks in parallel => https://stackoverflow.com/questions/23805915/run-parallel-test-task-using-gradle
  * Faster than others because of incremental builds
* Adoption rate increases (Android, Spring & many other open source projects)
* Performance tuning with website => https://docs.gradle.org/nightly/userguide/performance.html
* https://gradle.org/maven-vs-gradle/


## Gradle Pitfalls

* Java 15 & Gradle Preview Features (add for compile task experimental parameters)
  * did not really work for the test task
  * switched back to non preview features
* Lombok & Gradle
  * Use Plugin or define all dependencies right
  * https://projectlombok.org/setup/gradle
* Gradle Settings (Use IntelliJ)
* Github Actions
  * build locally but not on GH Actions
  * Updated Gradle to 6.7 (Support for Java 15)