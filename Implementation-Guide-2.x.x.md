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
    compile 'com.github.Kaufland.andcouchbaseentity:couchbase-entity-api:2.0.1'
    apt 'com.github.Kaufland.andcouchbaseentity:couchbase-entity:2.0.1'
    ```

3. optional if you use Couchbase 2.x.x (provides allready implemented connector)
    ```
    compile 'com.github.Kaufland.andcouchbaseentity:couchbase-entity-connector:2.0.1@aar'
    ```


   hint: for own connector see 

   [**Connector**](https://github.com/Kaufland/andcouchbaseentity/blob/master/couchbase-entity-api/src/main/java/kaufland/com/coachbasebinderapi/PersistenceConfig.java)

   [**Example**](https://github.com/Kaufland/andcouchbaseentity/blob/master/couchbase-entity-connector/src/main/java/kaufland/com/couchbaseentityconnector/Couchbase2Connector.java)



4. Configure library 

* Add the following Code in your Application.class

``` java
    @Override
    public void onCreate() {
        super.onCreate();
        PersistenceConfig.configure(new Couchbase2Connector() {
            @Override
            protected Database getDatabase(String name) {
                if (DB.equals(name)) {
                    return Application.this.getDatabase();
                }
                throw new RuntimeException("wrong db name defined!!");
            }
        });
    }
```
hint: for other databases implement your own connector

  
 * Annotate classes to generate entities (All generated Classes have the suffix Entity or Wrapper(used for child entities or map wrapping)
  
  ``` java
@Entity(database = Application.DB)
public class Product {

    @Constant(value = "type", constant = "product")
    private String type;

    @Field("name")
    @Default("unknown")
    private String name;

    @Field("comments")
    private List<UserComment> comments;

    @Field(value = "image")
    private Blob image;

}
   ```

 * Use generated classes and be happy :-)

 ``` java
   ProductEntity.create().setName("Beer").
                    setComments(new ArrayList<>(Arrays.asList(UserCommentEntity.create().setComment("very awesome"), 
   UserCommentEntity.create().setComment("tasty")))).
                    setImage(new Blob("image/jpeg", getResources().openRawResource(R.raw.ic_kaufland_placeholder))).
                    save();
                
 ```
  * hint: to modify childEntities its neccessary to invoke setter before save the parent entity
  
 ``` java
        ArrayList<UserCommentEntity> data = getParentEntity().getComments();
        data.remove(0);
        try {
            getParentEntity().setComments(data).save();
        } catch (CouchbaseLiteException e) {
            Log.e(TAG, "failed to save Entity", e);
        }
                
 ```  