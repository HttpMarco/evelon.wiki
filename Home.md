Welcome to the **Evelon wiki** where the **magic** happens 🧙‍♂️🧝‍♂️

# Dependency
Maven:
```xml
<repository>
    <id>bytemc</id>
    <url>https://s01.oss.sonatype.org/content/repositories/snapshots/</url>
</repository>
<dependency>
    <groupId>dev.httpmarco.evelon</groupId>
    <artifactId>evelon-common</artifactId>
    <version>VERSION</version>
</dependency>
<dependency>
    <groupId>dev.httpmarco.evelon</groupId>
    <artifactId>evelon-sql-mariadb</artifactId>
    <version>VERSION</version>
</dependency>
```

Gradle:
```gradle
compile "dev.httpmarco.evelon:evelon-common:VERSION"
compile "dev.httpmarco.evelon:evelon-sql-mariadb:VERSION"
```