# Projects investigated:


| Project       | Local Issues  | Remote Issues |
| ------------- | ------------- | ------------- |
|  [github.com/FlakyTestDetection/guice](https://github.com/FlakyTestDetection/guice) |  No test data found (file is not created)  |  custom build file doesn't call maven verify|
| [https://github.com/FlakyTestDetection/raven-java.git](https://github.com/FlakyTestDetection/raven-java.git) |  using TestNG | Error1 |
| [https://github.com/FlakyTestDetection/RxJava](https://github.com/FlakyTestDetection/RxJava) |  gradle | gradle |
| [https://github.com/FlakyTestDetection/killbill](https://github.com/FlakyTestDetection/killbill/) | using TestNG  | not running mvn verify |





#Error1:
[WARNING] Could not transfer metadata edu.gmu.swe.surefire:diff-coverage-listener:1.0-SNAPSHOT/maven-metadata.xml from/to codehaus-snapshots (https://nexus.codehaus.org/snapshots/): nexus.codehaus.org: Name or service not known
[WARNING] Failure to transfer edu.gmu.swe.surefire:diff-coverage-listener:1.0-SNAPSHOT/maven-metadata.xml from https://nexus.codehaus.org/snapshots/ was cached in the local repository, resolution will not be reattempted until the update interval of codehaus-snapshots has elapsed or updates are forced. Original error: Could not transfer metadata edu.gmu.swe.surefire:diff-coverage-listener:1.0-SNAPSHOT/maven-metadata.xml from/to codehaus-snapshots (https://nexus.codehaus.org/snapshots/): nexus.codehaus.org: Name or service not known
Downloading: https://repository.apache.org/snapshots/edu/gmu/swe/surefire/diff-coverage-agent-bootpath/1.0-SNAPSHOT/maven-metadata.xml
Downloading: https://nexus.codehaus.org/snapshots/edu/gmu/swe/surefire/diff-coverage-agent-bootpath/1.0-SNAPSHOT/maven-metadata.xml
[WARNING] Could not transfer metadata edu.gmu.swe.surefire:diff-coverage-agent-bootpath:1.0-SNAPSHOT/maven-metadata.xml from/to codehaus-snapshots (https://nexus.codehaus.org/snapshots/): nexus.codehaus.org
[WARNING] Failure to transfer edu.gmu.swe.surefire:diff-coverage-agent-bootpath:1.0-SNAPSHOT/maven-metadata.xml from https://nexus.codehaus.org/snapshots/ was cached in the local repository, resolution will not be reattempted until the update interval of codehaus-snapshots has elapsed or updates are forced. Original error: Could not transfer metadata edu.gmu.swe.surefire:diff-coverage-agent-bootpath:1.0-SNAPSHOT/maven-metadata.xml from/to codehaus-snapshots (https://nexus.codehaus.org/snapshots/): nexus.codehaus.org