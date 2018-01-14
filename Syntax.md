# Syntax

#### A look at Imports, Styling, Variables, Templates, Functions, Events, Method-calls, and Data-selectors

Lets take a look at the base language first, without the fancies.

![](https://image.ibb.co/bvgFmm/Base_language_capture.png)
***
#### Let's  get a bit more sophisticated, and talk about templates & their style inheritance.

![](https://image.ibb.co/jChXXR/Base_language_capture_2.png)

**NOTE:** Appending values simply re-runs the property-change directive with the next value, while also flagging whether or not the values provided are the last values to be appended. This allows you to create counters (among other things) depending on the languages implementation.
***
### Before we move on to Functions and Methods, lets talk about selectors.
Selectors are a way of traversing the hierarchy of a given set of UI components.
For the sake of this example, we will pretend that we included XML into our UI project, in an effort to specify the layout/hierarchy of the UI components.
```xml
<window name="window">
   <button name="ButtonA" id="button" />
   <image name="ImageA" id="image" />
</window>
```

As stated previously, we can use a selector to select a group of UI components to style, or select a group of UI components to look into for more UI to style.

Playing off the XML example above, we will go inside the window, and select some element we want.

![](https://image.ibb.co/ktwjCR/Base_language_capture_3.png)

It is worth mentioning that there is no depth of descendants you cannot reach. This is philosophically deep. It implies we can use the following pseudo-code:

`1st-element > 2nd-element .. > N'th-element {}`