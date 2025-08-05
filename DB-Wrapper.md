## A wrapper of SQLite with ORM support for simple DB usage purpose
No complicated setup, no complicate code   
If your application does not require complicated DB design, lets speed it up with `WindDB`

## &#128204; Setup

In your application, initialize the WindDB with a few simple steps

```Java
public class BambooApplication extends Application {
    @Override
    public void onCreate() {
        Context context = getApplicationContext();
        
        // Setup table. No need to write SQL script to create table
        // Just define your table model. 
        WindDB.setTables(Reminder.class, TrashItem.class);

        // Setup migration
        WindDB.setMigrations(Build100.class);
        
        // Initialize DB
        // BuildConfig.VERSION_CODE is your app version code. For example, 100
        WindDB.init(context, "your-database-name", BuildConfig.VERSION_CODE);
        WindDB.$.getWritableDatabase();
    }
}
```

## &#128204; Define table
Your table must extends `CWTable` class. Each table has a unique `hash` string that used as ID of table.   

For example
```Java
public class Reminder extends CWTable {
    // Can configure the column name and set index
    @Column(name = event_id, indexing = true)
    private String eventId;

    @Column(name = node_id, indexing = true)
    private String nodeId;


    @Column(name = "alarm_time")
    private Date alarmTime;

    // Support various data type (primitive type, arrays, enum, List, Map, etc.)
    private String title;
    private TimeUnit beforeUnit;
    private int[] time;
    private boolean alarm;
    
    // Temporary fields with transient. Will not store to DB
    private transient String temp;
}
```

Normally, the table name is same as class name.   
But you also can configure the table name with `@Entity`
```Java
@Entity(name="event_reminder")
public class Reminder extends CWTable {
}
```

## &#128204; Migration
If you upgrade your software and have DB change, you need to write migration SQL script.  
But with WindDB, you can do that with some simple Java Code.

```Java
public class Build100 extends CWBuild {
    @Override
    public int getVersion() {
        // version number of 100. It should be synced with version in gradle build
        return 100;
    }

    @Override
    public void handle(SQLiteDatabase sqLiteDatabase) {
        // do something with DB/files/data here. For example:

        // ------>>> insert/update data
        // for (Note note : WindDB.$.findAll(Note.class)) {
        //      note.setSomething( ???);
        //      WindDB.$.update(note);
        // }

        // ------>>> Add more table
        // WindDB.$.createTable(Note.class);

        // ------>>> alter column
        // String sql = "ALTER TABLE " + WindDB.getTableName(Note.class)  + " ADD COLUMN title TEXT;";
        // sqLiteDatabase.execSQL(sql);

        // ------>>> Remove the directory
        // CWFileUtils.clearDir(AppDir.getDataDir());

        // ------>>> Remove the preferences
        // SharedPreferences.Editor editor = AppSession.prefs().edit();
        // editor.remove(AppKey.BUNDLE_DATA);
        // editor.apply();
    }
}
```
Some supported function
* `WindDB.$.createTable(Class<? extends CWTable> clazz)`
* `WindDB.$.dropTable(Class<? extends CWTable> clazz)`
* `WindDB.$.addColumn(Class<? extends CWTable> clazz, String colName, String type)`
* `WindDB.$.createIndex(Class<? extends CWTable> clazz, String colName)`


***

## &#128204; Insert/Update

* `<T extends CWTable> long insert(Iterable<T> entities)`
* `<T extends CWTable> long insert(T... entities)`
* `<T extends CWTable> int update(T... entities)`
* `<T extends CWTable> int update(Iterable<T> entities)`
* `<T extends CWTable> int update(T entity, String[] columns)`
* `<T extends CWTable> int update(Iterable<T> entities, String[] columns)`
* `<T extends CWTable> boolean upsert(T entity)`

$\color{red}{\textsf{Note: each entity must set the hash}}$    
The insert/update is performed with transaction and rollback if failed

**Example-1:** Insert new data
```Java
Reminder item = new Reminder();
item.setHash(CWAndroidUtils.randomHash(null, "seed")); 
long id = WindDB.$.insert(item);

// You can insert many item with different class type
// Id of lasted inserted row or -1 if error occurs
long id = WindDB.$.insert(reminder, event, note);

// Insert list of items
List<Reminder> items = new LinkedList<>();
WindDB.$.insert(items);
```

**Example-2:** Update data
```Java
Reminder item = WindDB.$.findByHash(Reminder.class, "hash ID");

// Update the whole data
item.setAlarmTime(new Date());
item.setTitle("Color the wind");
WindDB.$.update(item);

// Update list of items
WindDB.$.update(item1, item2);

// Update given column only to avoid asynchronous problem if two thread update table at the same time
// SQL: Update Reminder SET title = {item.title}, alarm_time = {item.alarmTime} where hash = {item.hash}
WindDB.$.update(item, new String[] {"title", "alarm_time"});
```

**Example-3:** Upsert data
```Java
// If the item exist in DB -> update, else insert new
WindDB.$.upsert(item);
```

## &#128204; Delete

* `<T extends CWTable> int delete(Iterable<T> entities)`
* <T extends CWTable> int delete(Class<T> type, String where, String[] args)
* `<T extends CWTable> int deleteByHash(Class<T> type, String hash)`
* `<T extends CWTable> int deleteByHash(Class<T> type, Collection<String> hashes)`
* `<T extends CWTable> int deleteByHash(Class<T> type, String... hashes)`
* `<T extends CWTable> int deleteByCol(Class<T> type, String col, String value)`
* `<T extends CWTable> int deleteByCol(Class<T> type, String col, Collection<String> values)`
* `<T extends CWTable> int deleteByCol(Class<T> type, String col, String... values)`
* `<T extends CWTable> int clear(Class<T> table)`

**Example**
```Java
// Delete entity
Reminder item = WindDB.$.findByHash(Reminder.class, "Hash ID");
WindDB.$.delete(item);

// Delete by hash
WindDB.$.deleteByHash(Reminder.class, "Hash ID");

// Delete record which has title = "Color the wind"
WindDB.$.deleteByCol(Reminder.class, "title", "color the wind");

// Clear all table
WindDB.$.clear(Reminder.class);

```

## &#128204; Query

* `<T extends CWTable> List<T> find(Class<T> tableClazz, String[] columns, String where, String[] args, String groupBy, String having, String orderBy, String limit)`
* `<T extends CWTable> List<T> find(Class<T> type, String[] columns, String where, String[] args)`
* `<T extends CWTable> List<T> findAll(Class<T> type)`
* `<T extends CWTable> T findByHash(Class<T> type, String hash)`
* `<T extends CWTable> List<T> findByHash(Class<T> type, Collection<String> hashes)`
* `<T extends CWTable> List<T> findByHash(Class<T> type, String... hashes)`
* `<T extends CWTable> List<T> findByCol(Class<T> type, String col, String value)`
* `<T extends CWTable> List<T> findByCol(Class<T> type, String col, Collection<String> values)`
* `<T extends CWTable> List<T> findByCol(Class<T> type, String col, String... values)`

**Example-1: Simple query**
```Java
// Find all table
List<Reminder> items = WindDB.$.findAll(Reminder.class);

// Find given record with Hash ID
Reminder item = WindDB.$.findByHash(Reminder.class, "Hash ID");

// Find record which has title = "Color the wind"
Reminder items = WindDB.$.findByCol(Reminder.class, "title", "Color the wind");
```

**Example-2: Complicated query**
```Java

// SELECT title, alarm_time FROM Reminder where event_id='xxx' AND node_id='zzz' ORDER BY title DESC LIMIT 5
String[] columns = new String[]{"title", "alarm_time"};
String where = "event_id = ? and node_id = ?";
String[] args = new String[] {"xxx", "zzz"};
String order = "title DESC"
List<Reminder> items = WindDB.$.find(Reminder.class, columns, where, args, order, "5")

// Select WHERE IN clause
// Note: columns = null -> return all columns
List<Reminder> items = WindDB.$.find(Reminder.class, null, "node_id IN (?, ?)", new String[]{"xxx", "yyy", "zzz"})
```

## Complicated Customer SQL with transaction

You can write your own complicated SQL and execute it.
```Java
// use transaction to ensure the integrity of data
SQLiteDatabase db = this.getWritableDatabase();
    db.beginTransactionNonExclusive();
    try {
        db.execSQL("DELETE FROM reminder WHERE alarm_time > ?", new Object[] {1145451});
        db.execSQL("DELETE FROM event WHERE event_id= ? ", new String[]{"1145451"});
        db.setTransactionSuccessful();

    } catch (Exception ex) {
        // Handle exception
    }
    db.endTransaction();
```





