### Read & Write
* `CWFileUtils.populateFilesList(File dir)`
* `CWFileUtils.readString(File file)`
* `CWFileUtils.read(File file)`
* `CWFileUtils.write(byte[] data, File file)`
* `CWFileUtils.write(InputStream stream, File file)`

### Read & Write
* `CWFileUtils.read(AssetManager assetMgr, String fileName)`
* `CWFileUtils.readString(AssetManager assetMgr, String fileName)`
``` Java
 |-- assets
 |    |-- images
 |    |   |-- color.png
 |    |-- setting
 |    |   |-- user.json
 |    |-- app.json
String user = CWFileUtils.readString(context.getAssets(), "setting/user.json")
byte[] img = CWFileUtils.read(context.getAssets(), "images/color.json")
```


### Delete File
* `CWFileUtils.deleteFile(File file)`
* `CWFileUtils.deleteFile(String filePath)`
* `CWFileUtils.deleteDir(File dir)`
* `CWFileUtils.deleteDir(String dirPath)`
* `CWFileUtils.clearDir(File dir)`
* `CWFileUtils.clearDir(String dirPath)`

### Move & Copy
* `CWFileUtils.moveFileToDir(File file, File dir)`
* `CWFileUtils.copyFile(File srcFile, File destFile)`
* `CWFileUtils.copyDir(File srcDir, File destDir)`
* `CWFileUtils.renameTo(File srcFile, File destFile)`
* `CWFileUtils.rename(File file, String newName)`

### Zip & Unzip
* `CWFileUtils.zipDir(@NonNull File dir, @NonNull File zipFile)`
* `CWFileUtils.unzipDir(@NonNull File zipFile, @NonNull File destDir)`