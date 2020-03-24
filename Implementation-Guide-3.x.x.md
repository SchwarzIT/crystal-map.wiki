1. Add it in your root build.gradle at the end of repositories:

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

2. Add gradle dependency

```
  implementation 'com.github.Kaufland.andcouchbaseentity:couchbase-entity-api:3.0.5'
  kapt 'com.github.Kaufland.andcouchbaseentity:couchbase-entity:3.0.5'
```

3. Optionally, if you use Couchbase 2.x.x (provides already implemented connector)

```
  implementation 'com.github.Kaufland.andcouchbaseentity:couchbase-entity-connector:3.0.5@aar'
```

**NOTE**: For custom connectors see 

[**Connector**](https://github.com/Kaufland/andcouchbaseentity/blob/master/couchbase-entity-api/src/main/java/kaufland/com/coachbasebinderapi/PersistenceConfig.java)

[**Example**](https://github.com/Kaufland/andcouchbaseentity/blob/master/couchbase-entity-connector/src/main/java/kaufland/com/couchbaseentityconnector/Couchbase2Connector.java)

4. Configure library 

* Add the following code in your Application.kt

``` kotlin
  @Override
  public void onCreate() {
      super.onCreate();
           PersistenceConfig.configure(object : Couchbase2Connector() {
            override fun getDatabase(name: String): Database {
                if (DB == name) {
                    return database!!
                }
                throw RuntimeException("wrong db name defined!!")
            }
        })
  }
```

**NOTE**: For other databases implement your own connector

 * Annotate classes to generate entities (all generated classes have the suffix Entity or Wrapper (used for child entities or map wrapping)
  
``` kotlin
@Entity(database = Application.DB)
@Fields(
        Field(name = "type", type = String::class, defaultValue = "product", readonly = true),
        Field(name = "name", type = String::class),
        Field(name = "comments", type = UserComment::class, list = true),
        Field(name = "image", type = Blob::class),
        Field(name = "identifiers", type = String::class, list = true)
)
open class Product
```

 * Use generated classes and be happy :-)
 ### There are two different ways to interact with the entity / mapWrapper
 
* Example 1: use fluent API to modify multiple properties. 

 ``` kotlin

ProductEntity.create().builder()
                        .setName("Wodka")
                          .setComments(listOf(UserCommentWrapper
                            .create().builder()
                              .setComment("feeling like touch the sky")
                                .exit())).setImage(Blob("image/jpeg", resources.openRawResource(R.raw.ic_kaufland_placeholder)))
                                   .exit().save()

 ```

 * Example 2: get / set data via kotlin property syntax

 ``` kotlin

 var data = ProductEntity.create()
     data.name = "Tomatoes"
     data.comments = listOf(UserCommentWrapper.create().builder().setComment("don't like there color").exit(),
                UserCommentWrapper.create().builder().setComment("worst experience ever!!").exit())
     data.image = Blob("image/jpeg", resources.openRawResource(R.raw.ic_kaufland_placeholder))
     data.save()


 ```
**NOTE**
: To modify child entities it's neccessary to invoke the setter before saving the parent entity
  
 ``` kotlin
  final List<UserCommentWrapper> data = getParentEntity().getComments();
  data.remove(position);
  try {
      ProductEntity entity = getParentEntity();
      entity.setComments(mComments);
      entity.save();
      } catch (PersistenceException e) {
      Log.e(TAG, "failed to save Entity", e);
      }
 ```  
