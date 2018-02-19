

## IDE
As this project uses [Project Lombok](https://projectlombok.org/) make sure you have the
[IntelliJ Lombok Plugin](https://github.com/mplushnikov/lombok-intellij-plugin) installed and
annotation processing enabled.

* minSdkVersion for android is 23
* gradle version 4.3.1

## Build

To build the project simply execute the `build` gradle task:
```bash
./gradlew clean build
```

When a parameter `minimal` is provided, certain tasks will be skipped to make the build faster.
e.g. `findbugs`, `checkstyle`, `javadoc` - tasks which results are not essential for a working build.
```bash
./gradlew clean build -Pminimal
```

### Create A Release
```bash
./gradlew final -Prelease.scope=patch|minor|major
```


### Release To Bintray
```bash
./gradlew clean build bintrayUpload
  -Prelease.stage=final
  -Prelease.scope=patch
  -PreleaseToBintray 
  -PbintrayUser=${username} 
  -PbintrayApiKey=${apiKey} 
```
