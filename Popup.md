<img src="https://github.com/vuthaiduy1990/android-wind-library/blob/master/tatsumaki_popup.gif" height="420px">
<img src="https://github.com/vuthaiduy1990/android-wind-library/blob/master/waiting_popup.gif" height="420px">
<img src="https://github.com/vuthaiduy1990/android-wind-library/blob/master/fubuki_popup.gif" height="420px">
<img src="https://github.com/vuthaiduy1990/android-wind-library/blob/master/custom_dialog.gif" height="420px">

## &#128204; Create a beautiful dialog/popup with few code but rich function
```Java
WindDialog popup = new WindDialog(context)
    .apply(DangerTemplate.instance())
    .setContentText("Won't be able to recover this love")
    .setButtonText(1, "Yes, delete it!");

// Setup button and event handler
popup.buttons().get(1).setOnClickListener(v -> {
   // Handle your delete action here
});

// Show dialog
popup.show();
```

## Find more DEMO and Sample Code here
- **[Demo](https://play.google.com/store/apps/details?id=the.wind.library.sample)**
- **[Bamboo Note Application](https://play.google.com/store/apps/details?id=the.wind.bamboo.note)**
- **[Sample Code 1](https://github.com/vuthaiduy1990/android-wind-library/blob/master/app/src/main/java/the/wind/library/sample/activity/fragment/DialogPage.java)**
- **[Sample Code 2](https://github.com/vuthaiduy1990/android-wind-library/blob/master/app/src/main/java/the/wind/library/sample/activity/fragment/CustomFormDialogPage.java)**

&nbsp;

## &#128204; Create alert, confirmation, info popup

![](https://github.com/vuthaiduy1990/android-wind-library/blob/master/screenshot/tatsumaki_popup.png)   
This popup use **LayoutType.TATSUMAKI**   
```java
WindDialog popup = new WindDialog(context)
    .apply(DangerTemplate.instance());
popup.setTitle("Lovemory!");
popup.setContentText("Won't be able to recover this love")   
```

### &#128296; Support some basic templates:
* `ConfirmTemplate`
* `InfoTemplate`
* `SuccessTemplate`
* `WarnTemplate`
* `DangerTemplate`
* `ErrorTemplate`
* `NotificationTemplate`
* `SupportTemplate`
* `LoadingTemplate`
* `ProgressTemplate`

## &#128204; Create custom Fubuki dialog
![](https://github.com/vuthaiduy1990/android-wind-library/blob/master/screenshot/fubuki_dialog.png)   
This popup use **LayoutType.FUBUKI**   
```Java
WindDialog dialog = new WindDialog(context, WindDialog.LayoutType.FUBUKI);
dialog.setTitle("The adventure");
dialog.setSubTitle("Go to go on");
dialog.setIcon(R.drawable.treasure_map)

// Add button
dialog.addButton(Button.Type.NEUTRAL, "Thinking", null)
    .setCustomIcon(R.drawable.ic_question)
    .setOnClickListener(v ->{
         // Handle button click event
    });
// Add more button you want
dialog.addButton(Button.Type.SUCCESS, "Let's go", null).setCustomIcon(R.drawable.ic_rocket);

// Set your custom layout
dialog.setContentView(R.layout.custom_fubuki_dialog_content);
```

## &#128204; Waiting popup and waiting mask

#### Show loading popup
```java
WindDialog popup = new WindDialog(context)
    .apply(LoadingTemplate.instance());
popup.setContentText("This process may take a long time");
popup.setTitle("Please wait!");
```

#### Show full screen waiting mask
```java
WindDialog popup = new WindDialog(view.getContext())
    .apply(ProgressTemplate.instance());
popup.getLayout().setBackground(null);
```

#### Show waiting mask on the dialog
```java
dialog.buttons().get(1).setOnClickListener(v -> {
    dialog.waitMe();
    // Execute your process in background here
});

// When your process done -> tell I'm done
// true: auto close dialog
// false: keep the dialog, dismiss waiting mask only
dialog.imDone(true);

```

## &#128204; Selection List Dialog

Your custom selection list dialog must extends `SelectionListDialog`   
```Java
public class CurrencyDialog extends SelectionListDialog<CurrencyWrapper> {
    
    public CurrencyDialog(@NonNull Context context) {
        super(context, SelectionMode.SINGLE, dataset);
        
        // Setup your dialog title, icon, size, etc. here
        // This dialog extends the WindDialog therefore can use setting of WindDialog also
    }
    
    // Define your data ID and display text
    @Override
    protected String itemId(@NonNull CurrencyWrapper itemData) {
        return itemData.getCode();
    }

    @Override
    protected String itemText(@NonNull CurrencyWrapper itemData) {
        return itemData.getDisplayText();
    }
}
```
Support two selection mode   
* `SelectionMode.SINGLE`: single selection
* `SelectionMode.MULTIPLE`: multiple selection

#### Enable search box and search engine
```Java
dialog.setSearchBoxVisible(true);
dialog.setSearchEngine(CWNLPEngine<CurrencyWrapper> engine);

setOnSearchBoxListener(new SearchBox.OnSearchListener() {
    @Override
    public int onSearch(EditText view, String oldInput, String newInput) {
        searchEngine.doMatching(newInput, handler);
	return adapter.getItemCount();
    }
});
```
For a detail sample, refer **[[CurrencyDialog.java](https://github.com/vuthaiduy1990/android-wind-library/blob/master/library/src/main/java/the/wind/library/dialog/CurrencyDialog.java)]**    
For Search Engine usage, refer **[Fake Search Engine](./Fake-Search-Engine)**

#### For customizing list item display
```Java
dialog.setCustomViewHolderGenerator(new SelectionListAdapter.ViewHolderGenerator<TimezoneWrapper>() {
    @Override
    public SelectionListAdapter.ViewHolder<TimezoneWrapper> newViewHolder(ViewGroup parent) {
        View view = inflater.inflate(R.layout.wl_dialog_timezone_list_item, parent, false);
        ViewHolder viewHolder = new ViewHolder(view);
        return viewHolder;
    }
})
```
Refer sample here **[[TimezoneDialog.java](https://github.com/vuthaiduy1990/android-wind-library/blob/master/library/src/main/java/the/wind/library/dialog/TimezoneDialog.java)]**   

## &#128204; Some predefined Selection List Dialog
#### Currency Selection Dialog
```Java
// For single selection
CurrencyDialog dialog = new CurrencyDialog(context);
dialog.setOnItemSelectionListener(new SelectionListDialog.OnItemSelectionListener<CurrencyWrapper>() {
    @Override
    public boolean onSelect(@NonNull SelectionListDialog<CurrencyWrapper> dialog, @NonNull View itemView, @NonNull CurrencyWrapper data) {
            Toast.makeText(getContext(), data.getDisplayText(), Toast.LENGTH_SHORT).show();
            return false;
        }
    })

// For multiple selection
dialog = new CurrencyDialog(context, SelectionListDialog.SelectionMode.MULTIPLE);
dialog.setOnMultiSelectionListener(new SelectionListDialog.OnMultiSelectionListener<CurrencyWrapper>() {
    @Override
    public boolean onSelect(@NonNull SelectionListDialog<CurrencyWrapper> dialog, List<CurrencyWrapper> items) {
        return false;
    }
});
```

#### Locale SelectionDialog
```Java
LocaleDialog dialog = new LocaleDialog(context);
```

#### Time Zone Selection Dialog
```Java
TimezoneDialog dialog = new TimezoneDialog(context);
```

#### Year & Month Selection Dialog
```Java
YearSelectionDialog dialog= new YearSelectionDialog(context);
YearMonthSelectionDialog dialog = new YearMonthSelectionDialog(context);
```


***

## &#128204; Full Methods & Configurations

#### &#128296; Show/hide popup
* ``void show()`: show with animation
* `void showImmediately()`: show without animation
* `void showImmediately(long timeout)`
* `void showDelay(long delay)`: time in milliseconds
* `void showDelay(long delay, long timeout)`: auto close dialog when timeout
* `void showDelay(long delay, long timeout, CWCallback<?> callback)`
* `void showTimeout(long timeout)`: auto close dialog when timout
* `void showTimeout(long timeout, CWCallback<?> callback)`

* `void dismiss()`: close dialog with animation
* `void dismissImmediately()`: dismiss without animation

Listen event
```Java
dialog.setOnShowListener(new DialogInterface.OnShowListener() {
    @Override
    public void onShow(DialogInterface dialog) {            
    }
});

dialog.setOnDismissListener(new DialogInterface.OnDismissListener() {
    @Override
    public void onDismiss(DialogInterface dialog) {
            
    }
});
```

#### &#128296; Set title and content text
* `WindDialog setContentText(CharSequence text)`
* `WindDialog setContentText(@StringRes int resId)`
* `void setTitle(@Nullable CharSequence title)`
* `void setTitle(int titleId)`

Sub title is valid for for Fubuki layout type only
* `WindDialog setSubTitle(@Nullable CharSequence subTitle)`: 
* `WindDialog setSubTitle(@StringRes int subTitleResId)`

#### &#128296; Set header icon
* `WindDialog setIcon(@DrawableRes int resId)`: set static icon
* `WindDialog setIcon(Bitmap bitmap)`
* `WindDialog setLottieIcon(@RawRes int resId)`: set animation icon   
For animation icon, you can get free JSON from https://lottiefiles.com/featured-free-animations
* `WindDialog setIconVisible(boolean visible)`
* `View icon()`

#### &#128296; Add button
* `WindDialog setButtonText(int idx, CharSequence text)`
* `WindDialog setButtonText(int idx, @StringRes int resId)`
* `Button addButton(Button btn`
* `Button addButton(int idx, Button btn)`
* `Button addButton(int idx, @NonNull Button.Type type, @NonNull CharSequence text, Button.InlineIcon icon)`
* `Button addButton(@NonNull Button.Type type, @NonNull CharSequence text, Button.InlineIcon icon)`
* `Button button()`: get the first button
* `List<Button> buttons()`: get all buttons

#### &#128296; Set custom view

For custom content view
* `View contentView()`: return content view layout
* `void setContentView(@LayoutRes int layoutResID)`: set custom content layout
* `void setContentView(@NonNull View view)`
* `void setContentView(@NonNull View view, @Nullable ViewGroup.LayoutParams params)`

For custom header/footer. Refer [Sample Code > extraHeaderAndFooterView(View view)](https://github.com/vuthaiduy1990/android-wind-library/blob/master/app/src/main/java/the/wind/library/sample/activity/fragment/DialogPage.java)
* `ViewGroup headerLayout()`: get header layout
* `View addViewToHeader(View view)`: add extra view to header
* `ViewGroup footerLayout()`: get footer layout
* `View addViewToFooter(int idx, View view)`: add extra view to footer
* `View addViewToFooter(View view)`

#### &#128296; Set position where to start showing popup

```java
dialog.setGravity(Gravity.START);
```
* `Gravity.START`
* `Gravity.END`
* `Gravity.TOP`
* `Gravity.BOTTOM`
* `Gravity.CENTER`

#### &#128296; Set showing animation
```Java
dialog.setInOutAnimType(WindDialog.InOutAnimType.SWEET_ALERT);
```
* `WindDialog.InOutAnimType.SWEET_ALERT`
* `WindDialog.InOutAnimType.FADE`
* `WindDialog.InOutAnimType.SLIDE_LEFT_2_RIGHT`
* `WindDialog.InOutAnimType.SLIDE_RIGHT_2_LEFT`
* `WindDialog.InOutAnimType.SLIDE_TOP_2_BOTTOM`
* `WindDialog.InOutAnimType.SLIDE_BOTTOM_2_TOP`

