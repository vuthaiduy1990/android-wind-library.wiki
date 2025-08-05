## &#128204; CWAndroidUtils

* `isNetworkConnected(Context context)`
* `isGpsAvailable(Context context)`
* `Size getScreenSize(Context context)`
* `Bitmap takeScreenshot(Activity activity)`
* `String randomHash(@Nullable Context context, String seed)`
* `void hideSoftKeyboard(@NonNull View view)`
* `void hideSoftKeyboard(@NonNull Activity activity)`
* `void showSoftKeyboard(@NonNull View view)`
* Copy text to clipboard: `void copyText(Context context, String label, String text)`
* `void openAppOnPlayStore(Context context)`
* `void shareApp(Context context)`
* `void sendEmail(Context context, String email, String subject, String body)`

## &#128204; CWColorUtils

* `String[] POKE_COLORS`
* `String randomColor()`
* `String randomPokeColor()`
* `String rgbToHex(int r, int g, int b)`

## &#128204; CWDateUtils
* `Date getStartOfDay(Calendar cal, Date date)`
* `Date getStartOfDay(Calendar cal)`
* `Date getEndOfDay(Calendar cal, Date date)`
* `Date getEndOfDay(Calendar cal)`
* `int diffDays(Date startDate, Date endDate)`

## &#128204; CWImageUtils

* `Bitmap drawableToBitmap(Drawable drawable)`
* `Bitmap drawbleToBitmap(Context context, int drawableRes)`
* `byte[] bitmapToBytes(Bitmap bitmap, Bitmap.CompressFormat format)`
* `Bitmap streamToBitmap(InputStream stream, int width, int height)`
* `Bitmap fileToBitmap(File imageFile, int width, int height)`
* `Bitmap loadBitmap(AssetManager assetMgr, String fileName)`
* `Bitmap loadBitmap(AssetManager assetMgr, String fileName, int width, int height)`
* `File write(Bitmap bmp, File file, Bitmap.CompressFormat format)`
* `Bitmap getRoundedBitmap(Bitmap bitmap, int pixels)`
* `Bitmap compress(String filePath, float maxWidth, float maxHeight, boolean checkRotation)`

## &#128204; WindFactory

* `List<CurrencyWrapper> getAvailableCurrencies()`
* `List<LocaleWrapper> getAvailableLocales()`
* `List<TimezoneWrapper> getAvailableTimezones()`