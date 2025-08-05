## &#128204; A simple wrapper of [GSON](https://github.com/google/gson) library
Don't mind about complicated configuration or how to use library because Windson is simple.

* `JsonElement serialize(Object obj)`
* `<T> T deserialize(JsonElement json, Class<T> clazz)`
* `<T> T deserialize(JsonElement json, Type type)`
* `<T> T parse(@NonNull String jsonString, Class<T> clazz)`
* `<T> T parse(@NonNull File jsonFile, Class<T> clazz)`
* `<T> T parse(@NonNull byte[] jsonBytes, Class<T> clazz)`
* `void write(Object obj, @NonNull File file)`

## &#128204; Configure

```Java
Windson.mock(new Windson(BuildConfig.DEBUG) {
    @Override
    protected void setBuilder(GsonBuilder builder) {
        super.setBuilder(builder);
        // you can customize the json builder here
    }
});
```

### Example-1: Serialize and Deserialize

```Java
public class YourWaifu {
   private String name;
   private int old;

   // Note: the Windson auto parse Date type to Long value (new Date().getTime())
   private Date birthday;

   private ThreadLevel type;
   private String[] skills;
   private List<String> items;

   // You can configure JSON file name
   @SerializedName("rtm")
   private Map<String, Rating> rateMap;

   // Will not parse transient member
   private transient String temporary;
}

public enum ThreadLevel {
   DEMON, DRAGON
}

public class Rating {
}

// Serialize data
Note: the Windson auto parse Date type to Long value (new Date().getTime())
JsonElement el = Windson.$.serialize(waifu);

// Write object to JSON file
Windson.$.write(waifu, new File("/path/json-file"));

// Read data from JSON file
YourWaifu waifu = Windson.$.parse(new File("/path/json-file"), YourWaifu.class);

```

Note: the Windson auto parse Date type to Long value (new Date().getTime())