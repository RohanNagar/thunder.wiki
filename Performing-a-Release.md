> Note: In order to perform a release, you must have write access to this repository.

Run the following commands to create a tagged release using the [Maven Release Plugin](https://maven.apache.org/guides/mini/guide-releasing.html).

```bash
$ mvn release:prepare
```

A prompt will appear to enter the release version numbers. Enter the same number, following semantic versioning (major.minor.patch), for each module. The release should be prepared and the plugin will push twice to this repository.

To finish and clean up, perform the release.

```bash
$ mvn release:perform
```

_Note: When pushing to Github, the plugin will ask for the passphrase for the SSH token associated with your Github account._