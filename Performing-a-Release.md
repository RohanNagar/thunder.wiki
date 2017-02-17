Run the following commands using the [Maven Release Plugin](https://maven.apache.org/guides/mini/guide-releasing.html).

```bash
$ mvn release:prepare
```

A prompt will appear to enter the release version numbers. Enter the same number, following systemic versioning, for each module. The release should be prepared and the plugin will push twice to this repository.

Next, perform the release in order to deploy the artifacts to S3.

```bash
$ mvn release:perform
```

_Note: The plugin will ask for the passphrase for the SSH token associated with this Github account._