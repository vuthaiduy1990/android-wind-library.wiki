<img src="https://github.com/vuthaiduy1990/android-wind-library/blob/master/tatsumaki_popup.gif" height="480px">
<img src="https://github.com/vuthaiduy1990/android-wind-library/blob/master/waiting_popup.gif" height="480px">
<img src="https://github.com/vuthaiduy1990/android-wind-library/blob/master/fubuki_popup.gif" height="480px">
<img src="https://github.com/vuthaiduy1990/android-wind-library/blob/master/custom_dialog.gif" height="480px">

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

## Find more DEMO here
- **[Demo](https://play.google.com/store/apps/details?id=the.wind.library.sample)**
- **[Bamboo Note Application](https://play.google.com/store/apps/details?id=the.wind.bamboo.note)**

&nbsp;

## &#128204; Create alert, confirmation, info popup

This popup use **LayoutType.TATSUMAKI**   
```java
WindDialog popup = new WindDialog(context)
    .apply(DangerTemplate.instance());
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

## &#128204; Some predefined custom dialog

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
dialog.setOnItemSelectionListener(new SelectionListDialog.OnItemSelectionListener<LocaleWrapper>() {
    @Override
    public boolean onSelect(@NonNull SelectionListDialog<LocaleWrapper> dialog, @NonNull View itemView, @NonNull LocaleWrapper data) {
        return false;
    }
});
```

#### Time Zone Selection Dialog
```Java
TimezoneDialog dialog = new TimezoneDialog(context);
dialog.setOnItemSelectionListener(new SelectionListDialog.OnItemSelectionListener<TimezoneWrapper>() {
    @Override
    public boolean onSelect(@NonNull SelectionListDialog<TimezoneWrapper> dialog, @NonNull View itemView, @NonNull TimezoneWrapper data) {
        return false;
    }
});
```

#### Year & Month Selection Dialog
```Java
YearSelectionDialog dialog= new YearSelectionDialog(context);
dialog.setOnItemSelectionListener(new SelectionListDialog.OnItemSelectionListener<Integer>() {
    @Override
    public boolean onSelect(@NonNull SelectionListDialog<Integer> dialog, @NonNull View itemView, @NonNull Integer year) {
        return false;
    }
});

YearMonthSelectionDialog dialog = new YearMonthSelectionDialog(context) {
    @Override
    protected boolean onSelection(@NonNull YearMonthSelectionDialog dialog, int year, int month) {
        return false;
    }
};
```

#### &#128296; Configure title and content text
* `WindDialog setContentText(CharSequence text)`
* `WindDialog setContentText(@StringRes int resId)`
* `void setTitle(@Nullable CharSequence title)`
* `void setTitle(int titleId)`

#### &#128296; Configure button

* `WindDialog setButtonText(int idx, CharSequence text)`
* `WindDialog setButtonText(int idx, @StringRes int resId)`
* `Button button()`: get the first button
* `List<Button> buttons()`: get all buttons
* `Button addButton(int idx, Button btn)`


## &#128204; Methods




