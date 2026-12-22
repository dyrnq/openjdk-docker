# openjdk-docker

Only build openjdk8 with debian trixie version. see [Dockerfile](https://github.com/dyrnq/openjdk-docker/blob/main/8/jdk/debian/Dockerfile.hotspot.releases.full)

> **Note**
>
> The upstream [`adoptopenjdk/openjdk8`](https://github.com/AdoptOpenJDK/openjdk-docker)
> images were deprecated after 2021-08-25 and stopped at **8u292-b10** (April 2021 CPU),
> built on Debian buster.
> This project continues from the very next release — **8u302-b08** — on Debian trixie.

e.g.

```bash
docker pull dyrnq/openjdk8:jdk8u514-b01-debian
```

tags
```bash
### JDK
dyrnq/openjdk8:jdk8u302-b08-debian
dyrnq/openjdk8:jdk8u312-b07-debian
dyrnq/openjdk8:jdk8u322-b06-debian
dyrnq/openjdk8:jdk8u332-b09-debian
dyrnq/openjdk8:jdk8u342-b07-debian
dyrnq/openjdk8:jdk8u345-b01-debian
dyrnq/openjdk8:jdk8u352-b08-debian
dyrnq/openjdk8:jdk8u362-b09-debian
dyrnq/openjdk8:jdk8u372-b07-debian
dyrnq/openjdk8:jdk8u382-b05-debian
dyrnq/openjdk8:jdk8u392-b08-debian
dyrnq/openjdk8:jdk8u402-b06-debian
dyrnq/openjdk8:jdk8u412-b08-debian
dyrnq/openjdk8:jdk8u422-b05-debian
dyrnq/openjdk8:jdk8u432-b06-debian
dyrnq/openjdk8:jdk8u442-b06-debian
dyrnq/openjdk8:jdk8u452-b09-debian
dyrnq/openjdk8:jdk8u462-b08-debian
dyrnq/openjdk8:jdk8u472-b08-debian
dyrnq/openjdk8:jdk8u482-b08-debian
dyrnq/openjdk8:jdk8u492-b09-debian
dyrnq/openjdk8:jdk8u502-b07-debian
dyrnq/openjdk8:jdk8u504-b01-debian
dyrnq/openjdk8:jdk8u512-b09-debian
dyrnq/openjdk8:jdk8u514-b01-debian
### JRE
dyrnq/openjdk8:jre8u302-b08-debian
dyrnq/openjdk8:jre8u312-b07-debian
dyrnq/openjdk8:jre8u322-b06-debian
dyrnq/openjdk8:jre8u332-b09-debian
dyrnq/openjdk8:jre8u342-b07-debian
dyrnq/openjdk8:jre8u345-b01-debian
dyrnq/openjdk8:jre8u352-b08-debian
dyrnq/openjdk8:jre8u362-b09-debian
dyrnq/openjdk8:jre8u372-b07-debian
dyrnq/openjdk8:jre8u382-b05-debian
dyrnq/openjdk8:jre8u392-b08-debian
dyrnq/openjdk8:jre8u402-b06-debian
dyrnq/openjdk8:jre8u412-b08-debian
dyrnq/openjdk8:jre8u422-b05-debian
dyrnq/openjdk8:jre8u432-b06-debian
dyrnq/openjdk8:jre8u442-b06-debian
dyrnq/openjdk8:jre8u452-b09-debian
dyrnq/openjdk8:jre8u462-b08-debian
dyrnq/openjdk8:jre8u472-b08-debian
dyrnq/openjdk8:jre8u482-b08-debian
dyrnq/openjdk8:jre8u492-b09-debian
dyrnq/openjdk8:jre8u502-b07-debian
dyrnq/openjdk8:jre8u504-b01-debian
dyrnq/openjdk8:jre8u512-b09-debian
dyrnq/openjdk8:jre8u514-b01-debian
```


- <https://github.com/AdoptOpenJDK/openjdk-docker/blob/master/8/jdk/debian/Dockerfile.hotspot.releases.full>
- <https://github.com/AdoptOpenJDK/openjdk8-binaries>
- <https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=hotspot>
- <https://adoptium.net/zh-CN/temurin/releases?version=8>