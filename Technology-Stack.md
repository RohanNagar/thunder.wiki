This page contains a list of tools and technologies that are being used in Thunder and Thunder development, outside of the code package dependencies.

## AWS Products
- [DynamoDB](https://aws.amazon.com/dynamodb/) for storing user data objects
- [SES](https://aws.amazon.com/ses/) for sending verification emails
- [EC2](https://aws.amazon.com/ec2/) for deploying Thunder as an application (in process of migrating away)

## Build, Test, Deploy
- [Docker](https://hub.docker.com/r/rohannagar/thunder) for easy application deployment
- [Travis CI](https://travis-ci.org/RohanNagar/thunder) for continuous integration and deployment of application jar to [Github Releases](https://github.com/RohanNagar/thunder/releases)
- [GitLab](https://gitlab.com/RohanNagar/thunder) for mirroring the repository and for building/pushing Docker images
- [Coveralls](https://coveralls.io/github/RohanNagar/thunder?branch=master) for code coverage reports
- [Dependabot](https://dependabot.com/) for keeping dependencies up to date
- [JitPack](https://jitpack.io/#RohanNagar/thunder) for publishing Maven releases