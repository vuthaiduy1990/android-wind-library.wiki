## Find more DEMO and Sample Code here
- **[Demo](https://play.google.com/store/apps/details?id=the.wind.library.sample)**
- **[Bamboo Note Application](https://play.google.com/store/apps/details?id=the.wind.bamboo.note)**
- **[Sample Code](https://github.com/vuthaiduy1990/android-wind-library/blob/master/app/src/main/java/the/wind/library/sample/activity/fragment/ImageSliderPage.java)**

## &#128204; Create image slider with full screen
<img src="https://github.com/vuthaiduy1990/android-wind-library/blob/master/screenshot/image-slider.jpg" height="420"/>

```xml
<the.wind.library.view.ImageSlider
    android:id="@+id/_imageSlider"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:maxDots="5"
    app:offscreen="3"
    app:textColor="@color/wl_neutral"
    app:textSize="@dimen/wl_text_small"
    app:titleColor="@color/wl_info"
    app:titleSize="@dimen/wl_text_big" />
```

```Java
private final ImageSlider.Data[] dataset = new ImageSlider.Data[]{
    new ImageSlider.Data(R.drawable.illustration_1, R.string.illustration_title, R.string.illustration_text),
    new ImageSlider.Data(R.drawable.illustration_2, 0, 0),
    new ImageSlider.Data(R.drawable.illustration_3, R.string.illustration_title, R.string.illustration_text),
   ....
};

ImageSlider imageSlider = rootView.findViewById(R.id._imageSlider);
imageSlider.setDataset(dataset);
imageSlider.setCurrentItem(0);

```

#### Methods
* `setDataset(Data[] dataset)`
* `void setOnPageChangeListener(ViewPager.OnPageChangeListener listener)`
* `setCurrentItem(int position)`
* `setMaxDots(int maxDots)`
* `setOffScreen(int offscreen)` : number of preload screen
* `setTextColor(@ColorInt int color)`
* `void setTextSize(@DimenRes int titleSize)`
* `void setTitleColor(@ColorInt int color)`
* `void setTitleSize(@DimenRes int titleSize)`

&nbsp;

## &#128204; Create introduction dialog

<img src="https://github.com/vuthaiduy1990/android-wind-library/blob/master/screenshot/introduction-dialog.jpg" height="420"/>

```Java
IntroductionDialog dialog = new IntroductionDialog(rootView.getContext());
dialog.setDataset(dataset);
int height = CWAndroidUtils.getScreenSize(rootView.getContext()).getHeight();
dialog.setMaxHeight((int) (height * 0.75f));
dialog.getImageSlider().setOffScreen(1);
dialog.getImageSlider().setMaxDots(15);
```