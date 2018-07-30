Build the image:

```bash
$ sudo docker build -t rohannagar/thunder:test .
```

Run the docker image:

```bash
$ sudo docker run -it -d \
-e AWS_ACCESS_KEY_ID=1234567890 \
-e AWS_SECRET_ACCESS_KEY=1234567890 \
-v $(pwd)/config/test-config.yaml:/home/config/config.yaml \
--net="host" \
--name thunder \
rohannagar/thunder:test
```

Run integration tests:

```bash
$ node scripts/src/test-runner.js
```