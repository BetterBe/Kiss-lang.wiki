### The Quickest means to an end.

First off, we need the JAR, so go download it [Here](https://sourceforge.net/projects/kiss-lang/files/), be sure to download the last modified KSS Jar. 

After you got that fair bit going for you, take notice that the current JVM implementation is written in **Kotlin**, and because of this, there's a little bit of boiler-plate we have to write (for now), though it's not much and it's worth the value it will bring in terms of project organization; It's also fair to note that its minimal boilerplate.

This tutorial will be written in **Java**, one will easily see how to convert to **Kotlin** if need be. Otherwise, I'll be making a **Kotlin** quick-start guide as well.

For this Quick-start, we are assuming that the editor of choice in IntelliJ IDEA. If you are using eclipse or another editor, you may have to adjust the file-path of the `.kss` file you would like to run.

We are also assuming that you have a UI library ready to be modified to allow components to be edited with KSS, but if you do not, don't fret- We'll be making test-level classes in **Java**


First off, there's only `3` boiler-plate classes we need to make to get this to work, and we'll be done in about 5 minutes [less if you c/p ;( ].


### The UI Class
We will be `implementing` a class called `KSSNode` into the super-class of all the UI we want to edit in the future.
For the sake of this quick-start, we will simply make a class called UIBaseClass, which all of our UI will extend from. Its worth noting that because this is a interface- you'll be able to choose if you want your super-class to implement KSSNode, or if you only want a specific subset of UI classes.

Lets get started.
If you're using **Kotlin** to follow along, you just need to implement `KSSNode` and skip implementing the functions in the following class.

We need a class with the following properties and methods, I'll explain afterward:

```java

public class UIBaseClass implements KSSNode {

    KSSNode kss_parent = null;
    String kss_id = "ui";
    String kss_name = "ui";
    ArrayList<KSSNode> kss_children = new ArrayList<KSSNode>();
    HashMap<String,KSSEvent> kss_eventList = new HashMap<String, KSSEvent>();
    HashMap<String,Object> kss_tags = new HashMap<String,Object>();

    public KSSNode getKss_parent() {
        return kss_parent;
    }

    public void setKss_parent(KSSNode kssNode) {
        kss_parent = kssNode;
    }

    public String getKss_id() {
        return kss_id;
    }

    public void setKss_id(String s) {
        kss_id = s;
    }

    public String getKss_name() {
        return kss_name;
    }

    public void setKss_name(String s) {
        kss_id = s;
    }

    public ArrayList<KSSNode> getKss_children() {
        return kss_children;
    }

    public HashMap<String, KSSEvent> getKss_eventList() {
        return kss_eventList;
    }

    public HashMap<String, Object> getKss_tags() {
        return kss_tags;
    }

    public Object setTag(String s, Object o) {
        return kss_tags.put(s,o);
    }

    public Object getTag(String s) {
        return kss_tags.get(s);
    }

    public void addChild(KSSNode kssNode) {
        kssNode.unparent();
        kssNode.setKss_parent(this);
        kss_children.add(kssNode);
    }

    public void removeChild(KSSNode kssNode) {
        kss_children.remove(kssNode);
    }

    public void unparent() {
        if(kss_parent!=null){
            kss_parent.removeChild(this);
        }
        setKss_parent(null);
    }

    public KSSEvent registerEvent(String s, KSSEvent kssEvent) {
        kss_eventList.put(s, kssEvent);
        return kssEvent;
    }

    public void getChildrenWithName(ArrayList<KSSNode> arrayList, String s) {
        for(KSSNode child : kss_children){
            if(child.getKss_name().equals(s)){
                arrayList.add(child);
            }
        }
    }

    public void getChildrenWithId(ArrayList<KSSNode> arrayList, String s) {
        for(KSSNode child : kss_children){
            if(child.getKss_id().equals(s)){
                arrayList.add(child);
            }
        }
    }
}
```

The parent and children portions refer to the hierarchy of UI components, the event-list will store event information, tags will store tag-information, and the name & id are used to interface with the object inside a `.kss` file. The getters/setters are exactly as they seem.

Now when we want a UI class to be able to interface with a KSS file, we just need to extend from this class; and that my friends is easy.

We will make a UI class which has a testing property we can modifier with a styler in a bit, and an event we will register with the object for use later on. If you do not understand what the event is for, I recommend looking at the syntax guidelines.
This class doesn't count as one of the boilerplate classes, its just an example of one we can now modify.

```java
public class UI extends UIBaseClass {

    KSSEvent testEvent = registerEvent("OnTest", new KSSEvent());

    boolean debounce = false;
}
```

### The Signal Class

Next, because we are using **Java** and not **Kotlin** right now- we need to quickly make our EventSignal usable for **Java** too.

We'll be making an abstract class called `Signal` and implement `KSSEventSignal`, and when we create a new signal (aka an event callback) we will be able to simply run it's `call()` method. The components of this class are self explanatory.

```java
abstract public class Signal implements KSSEventSignal{

    KSSEvent event = null;

    public KSSEvent getEvent() {
        return event;
    }

    public void setEvent(KSSEvent kssEvent) {
        event = kssEvent;
    }

    public void disconnect() {
        event.disconnect(this);
    }

    public void reconnect() {
        event.connect(this);
    }

}
```

### Lastly, The Styler. The Meat.

The last thing we need is a styler, so that we can detect when a property is being changed and change it. We'll be able to log variable changes as well. The Styler is what links a KSSNode to the `.kss` file for editing, and will give you a complete facilitation for editing any given object, via these pseudo-code methods:

```java
    void setString(item : KSSNode, property_name : String, string : String, isLastValue : Boolean){}

    void setNumber(item : KSSNode, property_name : String, number : Float, number_type : NumberTypes, isLastValue : Boolean){}

    void setVec2(item : KSSNode, property_name : String, x : Float, y : Float, isLastValue : Boolean){}

    void setVec3(item : KSSNode, property_name : String, x : Float, y : Float, z : Float, isLastValue : Boolean){}
  
    void setVec4(item : KSSNode, property_name : String, x : Float, y : Float, z : Float, w : Float, isLastValue : Boolean){}

    void setRGB(item : KSSNode, property_name : String, r : Float, g : Float, b : Float, isLastValue : Boolean){}

    void setRGBA(item : KSSNode, property_name : String, r : Float, g : Float, b : Float, a : Float, isLastValue : Boolean){}

    void setUDim2(item : KSSNode, property_name : String, scaleX : Float, offsetX : Float, scaleY : Float, offsetY : Float, isLastValue : Boolean){}

    void setVariable(variable : String, value : Any?){}

    void setBoolean(item : KSSNode, property_name: String, bool : Boolean, isLastValue: Boolean){}

    void setNull(item : KSSNode, property_name: String, isLastValue: Boolean){}
```

We will create a class called `UIStyler` that extends from `KSSStyler`. This class will be using the `setBoolean` and `setVariable` methods to set boolean properties in any given KSSNode, and log whats being set as a variable (respectively).

Under the setBoolean method we will check if the KSSNode being edited is a instance of our UI class, in which case its debounce property is available to edit. Then we set it to the Boolean given in the method.

Here is our class, nothing fanciful:

```java
public class UIStyler extends KSSStyler {

    public void setVariable(String variable, Object value) {
        System.out.print("Setting " + variable);
        System.out.println(" to " + value.toString());
    }

    public void setBoolean(KSSNode item, String property_name, boolean bool, boolean isLastValue) {
        if(item instanceof UI){
            switch(property_name){
                case "debounce":
                    ((UI) item).debounce = bool;
                    System.out.println("debounce is " + bool);
            }
        }
    }
}
```

That's everything we need, short of a main class. Lets get that out of the way now.

In the `MainClass` we'll be instance the `UIStyler` class we just made, creating a native-method to call from inside the `.kss` file we run, add a UI to the list of affected UI, and make sure the event we registered inside it fires.
We'll be assuming the file we are running is under the src folder.
```java
public class MainClass {
    public static void main(String[] args){

        KSSStyler styler = new UIStyler();

        KSSMethod anonymousMethod = new KSSMethod() {
            public void call() {
                System.out.println("TEST METHOD CALL");
            }
        };

        styler.setMethod("test",anonymousMethod);

        UI ui = new UI();
        styler.addAffected(ui);//This will let the Styler know it can work with this node.

        styler.runFile(Packaging.Companion.get("\\src\\testing.kss"));//running the file

        ui.testEvent.fire();//firing the test event we have inside the ui.

    }
}
```

Lastly, here's the `.kss` file I've comprised for the test.

```css
var hello: 100
var goodbye: vec4(0,0,0,1)

ui{
    debounce: true
}

var connection = ui : OnTest{
    debounce: false
}

*test()

connect connection
```

Everything should work the way you might expect, and if you didn't change anything- you should get the following output:

```
Setting hello to 100.0
Setting goodbye to KSS-Vec4[x: 0.0, y: 0.0, z: 0.0, W: 1.0]
debounce is true
TEST METHOD CALL
debounce is false
```

Congradulations. You can use the styler to modify any UI you so desire.
