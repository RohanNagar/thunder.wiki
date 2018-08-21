This page contains a list of tools and technologies that are being used in Thunder and Thunder development, outside of the code package dependencies.

## AWS Products
- [DynamoDB](https://aws.amazon.com/dynamodb/) for storing user data objects
- [SES](https://aws.amazon.com/ses/) for sending verification emails

## Build, Test, Deploy
- [Docker](https://hub.docker.com/r/rohannagar/thunder) for easy application packaging/deployment
- [Kubernetes](https://kubernetes.io) for running Thunder in the cloud
- [Travis CI](https://travis-ci.org/RohanNagar/thunder) for continuous integration and deployment of application jar to [Github Releases](https://github.com/RohanNagar/thunder/releases)
- [GitLab](https://gitlab.com/RohanNagar/thunder) for mirroring the repository and for building/pushing Docker images
- [Codecov](https://codecov.io/gh/RohanNagar/thunder) for code coverage reports
- [Dependabot](https://dependabot.com/) for keeping dependencies up to date
- [Maven Central](https://search.maven.org/search?q=g:%22com.sanctionco.thunder%22%20AND%20a:%22client%22) for publishing Maven releases of the Java client
- [Javadoc.io](http://javadoc.io/doc/com.sanctionco.thunder/client) for hosting Javadoc for all Java modules