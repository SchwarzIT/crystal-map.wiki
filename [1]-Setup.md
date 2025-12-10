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

[![](https://jitpack.io/v/SchwarzIT/andcouchbaseentity.svg)](https://jitpack.io/#SchwarzIT/andcouchbaseentity)

```
  implementation "com.github.SchwarzIT.crystal-map:crystal-map-api:$latest_version"
  //latest and greatest ksp processor to see how to setup ksp see https://kotlinlang.org/docs/ksp-quickstart.html
  ksp("com.github.SchwarzIT.crystal-map:crystal-map-ksp:${latest_version}")
  //legacy kapt version of the processor
  //kapt 'com.github.SchwarzIT.crystal-map:crystal-map-processor:${latest_version}'
  //optional CouchbaseLite Connector
  implementation "com.github.SchwarzIT.crystal-map:crystal-map-couchbase-connector:${latest_version}@aar"
```
