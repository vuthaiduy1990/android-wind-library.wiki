## 📌 Take one second to create beautiful menu
Have you ever found any simple way to create an action menu, or toolbar menu or sidebar menu   
Let see `WindActionMenu` class that extends powerful feature from `WindDialog`   

## Find more DEMO and Sample Code here
- **[Demo](https://play.google.com/store/apps/details?id=the.wind.library.sample)**
- **[Bamboo Note Application](https://play.google.com/store/apps/details?id=the.wind.bamboo.note)**
- **[Sample Code](https://github.com/vuthaiduy1990/android-wind-library/blob/master/app/src/main/java/the/wind/library/sample/activity/fragment/ActionMenuPage.java)**

## 📌 Create an action menu

<img src="https://github.com/vuthaiduy1990/android-wind-library/blob/master/screenshot/action_menu.jpg" height="420px">

```Java
WindActionMenu menu = new WindActionMenu(context);

// Add items
menu.addItem(id, icon, label);
menu.addItem(R.id.wind_menu_item_set_background, R.drawable.wl_ic_edit, R.string.wind_menu_item_set_background);

// Set selection event
menu.setOnItemSelectListener(new WindActionMenu.OnItemSelectListener() {
    @Override
    public void onSelect(int id) {
        if (id == R.id.wind_menu_item_set_background) {
           // Handle menu item selection
        } else if (id == R.id.wind_menu_item_set_color) {

        }
        // more item here
    }
});

// Configure menu before showing
menu.setOnMenuConfigListener(new WindActionMenu.OnMenuConfigListener() {
    @Override
    public void onConfig(ViewGroup menuHolder) {
       View settingItem = menuHolder.findViewById(R.id.wind_menu_item_setting);
       settingItem.setVisibility(View.GONE);
    }
});

```

## 📌 Create an sidebar menu

![](https://github.com/vuthaiduy1990/android-wind-library/blob/master/screenshot/sidebar_menu.png)   
Sidebar menu come with option `WindActionMenu.MenuType.SIDEBAR`
```Java
// Sidebar menu come with option 
WindActionMenu menu = new WindActionMenu(view.getContext(), WindActionMenu.MenuType.SIDEBAR);
// Add items here
menu.show();
```


## 📌 Create an toolbar menu
![](https://github.com/vuthaiduy1990/android-wind-library/blob/master/screenshot/toolbar_menu.png)   
Sidebar menu come with option `WindActionMenu.MenuType.TOOLBAR`
```Java
WindActionMenu menu = new WindActionMenu(view.getContext(), WindActionMenu.MenuType.TOOLBAR);
// Add items here
menu.show();
```

## 📌 Methods

* `View addItem(@IdRes final int id, @DrawableRes int iconResId, @StringRes int textResId)`   
Set `iconResId= 0` to hide the icon   
Set `textResId = 0` to hide the label    
* `View addItem(@IdRes final int id, @DrawableRes int iconResId, @StringRes int textResId, boolean vip)`   
Set `vip = true` to show the PRO marker

* `WindActionMenu setItemBackground(@DrawableRes int drawableId)`
* `WindActionMenu setItemTextColor(@ColorInt int color)`
* `WindActionMenu setItemTextSize(@DimenRes int size)`
* `WindActionMenu setItemIconSize(@DimenRes int size)`
* `WindActionMenu setItemIconColor(@ColorInt int color)`

