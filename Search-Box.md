## &#128204; Quick way to create a search box

```xml
<the.wind.library.view.SearchBox
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:gravity="center_vertical|start"
    app:lazyTime="300"
    app:hint="Color the wind"/>

SearchBox searchBox = view.findViewById(R.id._searchBox);
```

## Find more DEMO and Sample Code here
- **[Demo](https://play.google.com/store/apps/details?id=the.wind.library.sample)**
- **[Bamboo Note Application](https://play.google.com/store/apps/details?id=the.wind.bamboo.note)**
- **[Sample Code](https://github.com/vuthaiduy1990/android-wind-library/blob/master/app/src/main/java/the/wind/library/sample/activity/fragment/SearchBoxPage.java)**

## &#128204; Full attributes and configuration

```xml
<the.wind.library.view.SearchBox
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:gravity="center_vertical|start"
    app:lazyTime="300"
    app:textSize="@dimen/wl_text_big"
    app:iconSize="@dimen/wl_icon"
    app:searchIcon="@drawable/ic_tag"
    app:resultCountVisible="true"
    app:closeVisible="true"
    app:compactMode="true"
    app:closeKeyboardOnSearch="true"
    app:hint="Color the wind"/>

// For other setting, for example, padding, margin, background, etc, extends from base Android View
```

## &#128204; Methods

#### Set suggestion data so that when user input text, the GUI will show hint popup
* `void setSuggestions(CharSequence... suggestions)`
* `<T extends INLPText> void setSuggestions(CWNLPEngine<T> nlpEngine)`

For example,
```java
// If user input "Ma", the GUI will show hint for "Mandarin" and "Mango"
String[] fruits = {"Apple", "Banana", "Cherry", "Mandarin", "Grape", "Kiwi", "Mango", "Pear"};
searchBox.setSuggestions(fruits);
```

#### Lazy Time
If user input quickly, the library will not trigger searching event for every characters.    
The library define a lazy time between each typing time. Default is 200 milliseconds.
```Java
// User can change via attribue
app:lazyTime="300"

// Or via methods
void setLazyTime(int milliseconds)
```

#### Others methods
* `void setBackground(Drawable background)`
* `void setGravity(int gravity)`
* `setCloseKeyboardOnSearch(boolean close)`
* `void closeSearch()`
* `setCompactMode(boolean compactMode)`
* `boolean isCompactMode()`
* `setHint(@StringRes int resId)`
* `void setHint(@Nullable String hint)`
* `String getText()`
* `void setTextSize(@DimenRes int resId)`
* `void setText(@Nullable String text)`
* `void setText(@StringRes int resId)`
* `void setIconSize(@DimenRes int resId)`
* `void setSearchIcon(@DrawableRes int resId)`

## &#128204; Event

#### Trigger every time the search input change
```Java
searchBox.setOnSearchListener(new SearchBox.OnSearchListener() {
    @Override
    public int onSearch(EditText view, String oldInput, String newInput) {
        // Handle your searching logic here
        // You can use CWNLPEngine to handle search event
        return 0; // return number of matching result
    }
});
```
For CWNLPEngine, refer [Fake Search Engine](./Fake-Search-Engine)


#### Listen when user click enter key
Normally, it will trigger OnSearchListener before trigger OnEnterListener
```Java
searchBox.setOnEnterListener(new SearchBox.OnEnterListener() {
    @Override
    public void onEnter(EditText view, String oldInput, String newInput) {

    }
});
```

#### Listen toggle search box
```Java
 _searchBox.setOnToggleListener(new SearchBox.OnToggleListener() {
    @Override
    public void onToggle(boolean compactMode) {

    }
});
```