We're excited to present the first glimpse of Pixate Freestyle on Android. Over the past few months, we've rewritten our early Android prototype framework from scratch using a unified architecture with our iOS version.

This post will demonstrate how to style a button using Pixate.

## Setting up

Pixate for Android is provided as a library jar that can be attached to your project. You may download the library from [here](pixate.jar). We also encourage you to grab the [source](PixateButton.zip) for our the demo app and play with it.

Our demo project comes fully configured with the Pixate library. Follow these steps to set it up in your ADT:

- Right-click at the Project Explorer to select `Import -> Existing projects into workspace`.
- Select `import from archive` and browse to the [PixateButton.zip](PixateButton.zip) file you've downloaded.
- In your workspace, click `Project -> Clean` to force a rebuild and remove any pending errors.
- Right click the `PixateButtonDemo` project and select `Run As -> Android Application`.


In case you'd like to start from scratch with your own project, you may follow these steps:

- Attach the Pixate [library](pixate.jar) JAR to your project. For example, in ADT, simply drop the JAR into the `libs` directory.
- Create a `default.css` file in your `assets` directory. In this file you'll define the styles of your application.
- Initialize Pixate in the main activity by making a call to _`Pixate.init(...)`_
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    Pixate.init(this);

    setContentView(R.layout.main);
}
```

## Button styling

For our first demo, we've chosen the Button View to demonstrate how it can be styled via CSS.

Our demo app displays a list of predefined color scheme items that will generate an initial CSS by tapping on them.

[[buttons-1.png]]

## Adding more styles

Our app generates a CSS that maps a style ID to a Button ID that was defined in the layout XML.
```xml
<Button
    android:id="@+id/button1"
    android:layout_width="260dp"
    android:layout_height="wrap_content"
    ... />
```
And in our css...
```css
#button1 {
   /* declarations... */
}
```
We made it a little easier to insert new styles. Press and hold a button to display the styles menu, then pick the style you would like to add.

[[buttons-2.png]]

## Button states

As you may have noticed, the initial state of the styled buttons does not indicate a pressed state when the button was clicked. In other words, our background is set for all of the button's states.

In the Android's layout XML you would have to define a drawable that specifies all the required states and set it as the button's background. Like this, for example:
```xml
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:drawable="@drawable/button_pressed"
        android:state_pressed="true" />
    <item android:drawable="@drawable/button_default" />
</selector>
```
In the CSS file, this can be defined as a pseudo class, just like that:
```css
#button1:pressed {
    backgroud-color: blue;
    color: white; /* sets the text color, in the case of a Button */
}
```

Adding a state to our button will cause it to react to clicking. Our demo adds a solid red background to demonstrate that.

Also note that right now we support the native state names, as defined by [Android](http://developer.android.com/guide/topics/resources/drawable-resource.html#StateList). In the near future we will support aliases for [Web CSS](http://www.w3.org/TR/css3-selectors/#UIstates) states and iOS states.

[[buttons-4.png]]

## Fonts

Setting the font is also straightforward. Press and hold a button to select the fonts option. This will inject a few font declarations for the selected button CSS. You can edit the CSS manually to set the font bigger or smaller. The app will pick up the change and will re-style the button immediately.

[[buttons-3.png]]

## Borders

Borders are easily changeable for our buttons. You can control the width of the border, and even set a gradient color to create a sense of depth for the button.

For example, apply this code to one of the buttons:
```css
#button1 {
    border-color: linear-gradient(black, orange);
    border-width: 3px;
}
```

[[buttons-5.png]]

## Backgrounds

You may also apply a 9-patch image as your button's background. The demo app includes a sample 9-patch `purple.9.png` under `res/drawable-mdpi`, and you can manually apply it to one of the buttons by setting a `background-image` declaration in the CSS:

```css
#button1 {
    background-image: url(purple.png); /* We omit the '.9' when requesting a 9-patch image */
}
```

[[buttons-6.png]]

## SVG

Last but not least, you may apply an SVG (Scalable Vector Graphics) as a button's background. Press and hold a button to select the SVG option. This will a couple of SVG background declarations for the selected button CSS.

[[buttons-7.png]]

## Conclusion

In this post we showed you how to use Pixate in order to style buttons in your app. We will continue to enhance these capabilities and expand them to other views, so stay tuned for more!

[Publishe: 2013-10-30]


