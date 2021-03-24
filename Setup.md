#### Add it in your root build.gradle at the end of repositories:

```
 buildscript {
    repositories {
        maven { url 'https://jitpack.io' }
    }
  }
  ...
  allprojects {
    repositories {
	maven { url 'https://jitpack.io' }
    }
  }
```

#### Add gradle dependency

latest_version

[![](https://jitpack.io/v/SchwarzIT/andcouchbaseentity.svg)](https://jitpack.io/#SchwarzIT/andcouchbaseentity)

```
  implementation 'com.github.schwarzit.andcouchbaseentity:couchbase-entity-api:${latest_version}'
  kapt 'com.github.schwarzit.andcouchbaseentity:couchbase-entity:${latest_version}'
```
