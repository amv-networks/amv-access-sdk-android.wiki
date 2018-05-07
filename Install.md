In order to integrate the sdk into your own app you need two things:
- api credentials to successfully register a device with a backend service
- an implementation of the `amv-access-sdk-spi` module

Currently there is only one such implementation which is `amv-hm-access-sdk`.
You can always refer to the example application or contact a developer if you need further information.

## `v0.3.0` or greater
From `v0.3.0` a hosted version of `hmkit` is used.

**Step 1.** Add the following lines to your root `build.gradle` at the end of repositories:
```groovy
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
        maven {
            url "http://jfrog.high-mobility.com/artifactory/gradle-00/"
        }
    }
}
```
**Step 2.** Add the dependency:

```groovy
dependencies {
    ...
    implementation "com.github.amv-networks.amv-access-sdk-android:amv-hm-access-sdk:${amvAccessSdkVersion}"
}
```


## `v0.2.0` or lower
Until `v0.2.0` the `hmkit` dependency must be available locally.

**Step 1.** Add the following lines to your root `build.gradle` at the end of repositories:
```groovy
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

**Step 2.** Add the `libs/` folder to your apps repositories:
```groovy
    repositories {
        ...
        flatDir {
            dirs 'libs'
        }
    }
```

**Step 3.** Copy the `hmkit-android-*.aar` file from `amv-hm-access-sdk/libs/` to your own `libs/` directory.

**Step 4.** Add the dependency:

```groovy
dependencies {
    ...
    implementation(name: 'hmkit-android', version: "${hmkitVersion}", ext: 'aar')
    implementation "com.github.amv-networks.amv-access-sdk-android:amv-hm-access-sdk:${amvAccessSdkVersion}"
}
```