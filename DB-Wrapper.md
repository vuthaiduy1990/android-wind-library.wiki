## A wrapper of SQLite with ORM support for simple DB usage purpose
No complicated setup, no complicate code   
If your application does not require complicated DB design, lets speed it up with `WindDB`

## Setup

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

## Define table
Your table must extends `CWTable` class. Each table has a unique `hash` string that used as ID of table.   

For example
```Java
public class Reminder extends CWTable {
    // Can configure the column name and set index
    @Column(name = event_id, indexing = true)
    private String eventId;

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

## Migration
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

## Insert/Update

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
```

## Delete

* `<T extends CWTable> int delete(Iterable<T> entities)`
* <T extends CWTable> int delete(Class<T> type, String where, String[] args)
* `<T extends CWTable> int deleteByHash(Class<T> type, String hash)`
* `<T extends CWTable> int deleteByHash(Class<T> type, Collection<String> hashes)`
* `<T extends CWTable> int deleteByHash(Class<T> type, String... hashes)`
* `<T extends CWTable> int deleteByCol(Class<T> type, String col, String value)`
* `<T extends CWTable> int deleteByCol(Class<T> type, String col, Collection<String> values)`
* `<T extends CWTable> int deleteByCol(Class<T> type, String col, String... values)`
* `<T extends CWTable> int clear(Class<T> table)`

## Query

## Customer query and execution


