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
    compile 'com.github.Kaufland.andcouchbaseentity:couchbase-entity-api:1.2.2'
    apt 'com.github.Kaufland.andcouchbaseentity:couchbase-entity:1.2.2'
    ```

3. Configure library 

* Add the following Code in your Application.class

``` java
    @Override
    public void onCreate() {
        super.onCreate();
        PersistenceConfig.configure(new PersistenceConfig.DatabaseGet() {
            @Override
            public Database getDatabase(String name) {
                if (DB.equals(name)) {
                    return Application.this.getDatabase();
                }
                throw new RuntimeException("wrong db name defined!!");
            }
        });
    }
```
  
 * Annotate classes to generate entities (All generated Classes have the suffix Entity)
  
  ``` java
@CblEntity(database = Application.DB)
public class Product {

    @CblConstant(value = "type", constant = "product")
    private String type;

    @CblField("name")
    private String name;

    @CblField("comments")
    private ArrayList<UserComment> comments;

    @CblField(value = "image", attachmentType = "image/jpg")
    private InputStream inputStream;
}
   ```
   * Use CblChild to define ChildEntities
   ``` java
@CblChild
public class UserComment {

    @CblField(value = "comment")
    private String comment;

    @CblField("user")
    @CblDefault("anonymous")
    private String userName;
}
   ```

 * Use generated classes and be happy :-)

 ``` java
   ProductEntity.create().setName("Beer").
                    setComments(new ArrayList<>(Arrays.asList(UserCommentEntity.create().setComment("very awesome"), UserCommentEntity.create().setComment("tasty")))).
                    setInputStream(getResources().openRawResource(R.raw.ic_kaufland_placeholder)).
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