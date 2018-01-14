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
***

### Okay now we can try out Functions, and Methods.

Firstly, let's note there is a difference. 
A Function, is a in-file block of code that allows you to control the flow of your styling program, however you please. This will mostly be used in conjunction with large tasks, events (which we will explore in a bit), and calling a function from outside of the file (such as in the native language.)

A function may contain styling directives, templates, variables, events- everything a file might (with the exclusion of imports).

It is also noteworthy that Functions are parameterless. This was purposeful in keeping implementations of the language light- any logic you might want to emulate can be done through simply referencing or creating variables. If you want more control later, you'll be interested in the DataSelectors portion of the syntax guide.

Lets take a look at an example of a function that colors everything in the window (as per XML example) to black:

![](https://image.ibb.co/g9so6m/Base_language_capture_4.png)

**What about Methods?**
Methods are means of running a callback that has been set in the host-language.
Methods are not editable from inside the styling sheet, and as such they are only callable.

Simply putting an `*` asterisk in front of a function-call will flag it as a method-call.

`*nativeMethod()`

 Will call the method whos binded to the styling-environment program witht he ID "nativeMethod".
The means of binding the method is up to the implementor, though it should be quite simple and abide by the Styler-specification, which can be viewed on this githubs Wiki.

**NOTE:** Functions/Methods can be called from within templates, styling-fields, other functions, or as a top-level call.
***
#### Things are about to get pretty crazy, Man.

You've come a long way. You've learnt to create and modify variables, style UI components, call functions and methods, and even use a couple templates. Now we get to the meat of the functionality; Of Which we are afforded quick prototyping of interdependent systems. Events will allow us to define and run styling-directives as callbacks to actions performed in the application!

### Events

For the sake of this syntax demonstration, we will be assuming `ButtonA` From our XML example is able to be clicked with the left-mouse-button, and right-mouse-button. When it is clicked, it will perform a callback in the form of an event. An Event is close-to the "Actor Model" of callbacks. Putting an event in your UI classes will depend on the language implementation, but will of course should abide by the general Event-specification found on this wiki.

When we left-click on the item, the event `OnLeftClick` will ring, and when we right-click on the item, the event `OnRightClick` will ring.

To define an event, we simply use the following format:
`stylingHeader : eventName {}`

Lets take a look at an example from our situation above:

![](https://image.ibb.co/ckMFmm/Base_language_capture_5.png)

It might go without saying that when we left-click ButtonA, we will make in invisible, and call a function.

There is though, a zesty feature, called event pointers. An event pointer works as such:
`Something Happens to itemA, so we style something else because of it.`

Of course we can accomplish this with simply calling a function, but it's a bit of syntactic sugar to allow us quick prototyping with, ofcourse, no performance loss.

The format for a pointer is as such: `stylingHeader : eventName  ->  stylingHeader`

Let's say we want to edit what happens to the Image when ButtonA is clicked- well, that's what this is for.
Let's take a look at an example:

![](https://image.ibb.co/hBFgbm/Base_language_capture_6.png)

If you need to change multiple UI components per-event, you should delegate that responsibility to a function call.

#### It's time to store an Event.

What if we want to define an event without running it? Like hey, I want to keep it here for later, and I dont really want to define it in a function either. I'm picky and I want to be able to control the event whenever I want. I want to enable it and disable it, and I want to be able to group events together if I so choose.

Well theoretically picky person, I got the solution for you.

If you would like to store an event as a variable, it will not run once you declare it. To store an event as a variable, the following format is employed:

`var eventVariableName = stylingHeader : eventName {}`

By default, this event will not be started. It will be defaulted to disabled.
If we want to enable it, we 'connect' it. If we want to disable it, we 'disconnect' the event. Lets look at an example:

![](https://image.ibb.co/fFh8p6/Base_language_capture_7.png)

You may connect or disconnect an event at any point in the program, including inside styling fields.
***
### The Final Battle: DataSelectors

There's something I didn't tell you. You can style items conditionally. For any example of this, its important to note that you need a meager level of abstract imagination when following an example, but no worries, we'll see them through.

When styling an item 'conditionally' we wouldn't want to check, perhaps, two things about either the styling-sheet, or the object itself. We want to know if a variable equals something (or does not equal something), and we also might want to see if an item has been 'flagged' with a value of some sort.

Well the variable part is self explanatory. What about the flagging? To allow the developer this ability, we have a list of "tags" inside any given UI component (as per library implementation). You can assign a arbitrary tag inside your UI component to whatever you might like as a value. Debounce anyone? 

I also didn't tell you how to assign a tag to an item. Inside a styling-field you can simple put:

`@tagName: value`

Substitute the tagName and value with whatever you might like. It will place a tag named 'tagName' into the UI component whos being modified, and make its value equal to the value specified.

A quick example of tagging an object:

![](https://image.ibb.co/cEaTp6/Base_language_capture_8.png)

Of course We are assuming we gave the window a OnOpen event, but you understand the concept.
Although not explicitely stated previously, you can ser variabled from inside a styling field. This allows greater control flow.

To set a variable inside a styling field, do the same as the tag, but with the following format:

`var varName: value`

#### Onto the conditionals.

What if we want to check if a debounce is set to true? What if we want to get only the elements who have a tag set to "Shipoopi"? Or not set to it?

The selectors you use to retreive items to style don't actually give you a singular item. They give you a list, which might contain 1 or more items. For example, if I had multiple buttons in our XML example, using `.button` to retrieve some would give me a list of all of them who have the ID. The Data-Selectors will specify which of those can be included in the list.

Lets look at the format, using the buttons as an example:

`.button[var varName = true, @clicked = true] {}`

In this quickly formatted example, we are checking if the variable "varName" is equal to true, and we are checking if the "clicked" tag exists and is equal to true, inside any of the given buttons. If both conditions are met, the UI is added to your list of items being styled.

You may apply a Data-Selector to any portion of a selection chain.

`.button[var debounce = true] > .subButton[var debounce = true] {} `

Lastly, you can use '!=' to check if something does *not* equal something.
Lets show a real example, quickly. We will assume that whenever a button is clicked, it will check if the window is open, and if it is, the button will call a native method. If not, it will call a different native method.
Note, this time the window is declaring the variable "open", not defining a tag in this example.

![](https://image.ibb.co/iY8ChR/Base_language_capture_9.png)



