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

**NOTE**: For custom connectors see 

[**Connector**](https://github.com/Kaufland/andcouchbaseentity/blob/master/couchbase-entity-api/src/main/java/kaufland/com/coachbasebinderapi/PersistenceConfig.java)

[**Example**](https://github.com/Kaufland/andcouchbaseentity/blob/master/couchbase-entity-connector/src/main/java/kaufland/com/couchbaseentityconnector/Couchbase2Connector.kt)
