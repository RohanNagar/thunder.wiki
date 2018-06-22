The Thunder Java client is available on [JitPack](https://jitpack.io/#RohanNagar/thunder). To add the client to your Gradle, Maven, sbt, or Leiningen project, follow the instructions given at that link. For Maven, you can also read the following instructions.

## Maven dependency

First, add the JitPack repository to your `pom.xml`.

```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>
```

Then, add the Thunder `client` artifact. The `client` artifact includes the `api` artifact, so there is no need to add both.

```xml
<dependency>
  <groupId>com.github.RohanNagar.thunder</groupId>
  <artifactId>client</artifactId>
  <version>${thunder.version}</version>
</dependency>
```

To determine the latest version available, check out the [README](https://github.com/RohanNagar/thunder/blob/master/README.md), the [GitHub releases page](https://github.com/RohanNagar/thunder/releases), or the [JitPack repository page](https://jitpack.io/#RohanNagar/thunder).

## Usage

Create a new `ThunderClient` instance with
  1. The endpoint to access Thunder over HTTP.
  2. Your application key.
  3. Your application secret.

> Note: The endpoint **must** end in a slash '/'.

```java
ThunderClient thunderClient = new ThunderBuilder("ENDPOINT", "USER-KEY", "USER_SECRET")
  .newThunderClient();
```

Any of the methods in `ThunderClient` are now available for use. For example, to get a user:

```java
PilotUser user = thunderClient
  .getUser("EMAIL", "PASSWORD")
  .execute()
  .body();
```