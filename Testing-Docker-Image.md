Make sure you have [Docker](https://docs.docker.com/install/#supported-platforms)
and [docker-compose](https://docs.docker.com/compose/install/) installed.

Build and run Thunder with local dependencies:
```bash
$ sudo docker-compose up -d
```

Wait for everything to come up, and then run integration tests without starting local dependencies:
```bash
$ node scripts/tools/test-runner.js -n
```