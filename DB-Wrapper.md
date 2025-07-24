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

## Delete

## Query

## Customer query and execution


