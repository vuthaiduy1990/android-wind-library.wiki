For `{your-project-dir}/build.gradle`
```java
allprojects {
    repositories {
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }
}
```
For `{your-project-dir}/app/build.gradle`
```java
dependencies {
    implementation 'com.github.vuthaiduy1990:android-wind-library:v4.0.0'
}
```

More installation repository here:  [JitPack](https://jitpack.io/#vuthaiduy1990/android-wind-library/v4.0.0)