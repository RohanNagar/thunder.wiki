The Thunder Java client is available on [JitPack](https://jitpack.io/#RohanNagar/thunder). To add the client to your Gradle, Maven, sbt, or Leiningen project, follow the instructions given at that link. For Maven, you can also read the following instructions.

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