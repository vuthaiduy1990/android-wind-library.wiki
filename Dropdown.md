## &#128204; Quick way to create a dropdown box
```xml
<the.wind.library.view.Dropdown
    android:id="@+id/_dropdown1"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"/>
```
```Java
// Define a sample data
public enum Color {
   ColorWithTheWind("Color of the wind"),
   Red("Red"),
   Yellow("Yellow"),
   One("Stuck with the known, fear the unknown");

   private final String text;
   Color(String text) {
      this.text = text;
   }
}

// Create adapter
DropdownAdapter<Color> adapter = new DropdownAdapter<>(context, Arrays.asList(Color.values()));
adapter.setDataTransformer(new DropdownAdapter.DataTransformer<Color>() {
    @Override
    public String dataToItemText(@NonNull Color itemData) {
       return itemData.name();
    }
    
    @Override
    public String dataToPopupText(@NonNull Color itemData) {
        return itemData.getText();
    }

    @Override
    public boolean compare(@NonNull Color a, @NonNull Color b) {
        return a.equals(b);
    }
});

// Set adapter
Dropdown dropdown = view.findViewById(R.id._dropdown1);
_dropdown1.setAdapter(adapter );
```

## Find more DEMO and Sample Code here
- **[Demo](https://play.google.com/store/apps/details?id=the.wind.library.sample)**
- **[Bamboo Note Application](https://play.google.com/store/apps/details?id=the.wind.bamboo.note)**
- **[Sample Code](https://github.com/vuthaiduy1990/android-wind-library/blob/master/app/src/main/java/the/wind/library/sample/activity/fragment/DropdownPage.java)**

## &#128204; Dropdown Methods

#### Set adapter and default selected
* `setAdapter(DropdownAdapter<?> adapter)`
* `<T> void setSelectedData(T data)`
* `void setSelection(int position)`
* `void setSelection(int position, boolean animate)`

#### Customize position and width
* `setDropDownHorizontalOffset(int pixels)`
* `void setDropDownVerticalOffset(int pixels)`
* `void setDropDownWidth(int pixels)`

## &#128204; DropdownAdapter Methods

* `void setItemTextColor(@ColorInt int color)`
* `void setItemTextSize(@DimenRes int sizeResId)`
* `void setPopupTextTextColor(@ColorInt int color)`
* `void setPopupTextSize(@DimenRes int sizeResId)`
* `void setPopupItemBackground(@DrawableRes int backgroundResId)`
* `void setPopupCheckboxSizeRestId(@DimenRes int sizeResId)`
* `void setPopupCheckboxSize(int size)`

## &#128204; Event
```java
dropdown.setOnItemSelectedListener(new Dropdown.OnItemSelectedListener() {
    @Override
    public void onItemSelected(AdapterView<?> parent, View view, int position, Object item) {
         Color color = (Color) item;
         _dropdown1.setSelection(position);
    }

    @Override
    public void onNothingSelected(AdapterView<?> parent) {
        // This method to be invoked when the selection disappears from this view. 
        // The selection can disappear for instance when touch is activated or when the adapter becomes empty.
    }
});
```
