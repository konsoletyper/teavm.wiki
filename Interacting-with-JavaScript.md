TeaVM runs in browser and can't be isolated from browser's environment.
Moreover, if you use TeaVM, you probably use it to alter an HTML page or draw something in Canvas element.
Of course, TeaVM can interact with built-in JavaScript APIs as well as with existing JavaScript libraries.
TeaVM was designed as a modular compiler, so core knows nothing about interaction with JavaScript.
You need a TeaVM extension for this purpose.
Fortunately, TeaVM comes with a bundled-in extension called JSO.
Also, there is DOM module, that has existing wrappers around popular browser APIs.
This section shows how to use JSO to interact with an existing JavaScript code.

Note, that if you are familiar with GWT, you can find that JSO concepts are quite similar to approach taken by GWT.


Maven dependencies
------------------

To create your own wrappers, you should include the following

```xml
<dependency>
  <groupId>org.teavm</groupId>
  <artifactId>teavm-jso</artifactId>
  <version>0.3.0</version>
</dependency>
```

To use existing wrapper, you may also include the following

```xml
<dependency>
  <groupId>org.teavm</groupId>
  <artifactId>teavm-dom</artifactId>
  <version>0.3.0</version>
</dependency>
```


Running JavaScript code from Java
---------------------------------

To execute JavaScript code, you should declare native method and mark it with [@JSBody](http://teavm.org/javadoc/jso/0.3.x/org/teavm/jso/JSBody.html) annotation.
`@JSBody` has two parameters.
First, `params`, specifies which names in JavaScript correspond to parameters in Java, by position.
The number of items of `params` array must be equal to the number of parameters of the method.
Second, `script`, is JavaScript code.
Currently, TeaVM does not validate the contents of `script`, so please be careful, since mistake here
can make the whole generated script unparseable.

Example:

```java
@JSBody(params = { "message" }, script = "console.log(message)")
public static native void log(String message);
```

`@JSBody` method is restricted to take and return only values of the following types, called transferable types:

* primitives, except for `long`;
* strings;
* overlay types (see below);
* array of transferable types.

Examples are: `int`, `boolean`, `short[][]`, `org.teavm.dom.html.HTMLElement[]`.
The following types are invalid: `java.lang.Object`, `java.lang.Short[]`, `java.util.Date`, `java.util.List`.

There no way to call Java methods directly from `@JSBody`, but you can pass overlay objects from Java to JavaScript,
so that JavaScript code invokes your Java code indirectly. See below.


Overlay types
-------------

Often you are not satisfied exchanging primitives with JavaScript.
JSO comes with concept of *overlay types*, similar to overlay types in GWT.
Overlay types allow to talk with JavaScript in terms of objects.
However, as JSO it built upon Java, overlay objects are almost regular Java objects,
so you get all advantages of static type system, IDE support, javadoc, etc.

An overlay type is an abstract class or an interface that meets the following conditions:

* It must extend or implement [JSObject](http://teavm.org/javadoc/jso/0.3.x/org/teavm/jso/JSObject.html) interface, directly or indirectly.
* It must not have member fields.
* All of its methods are either abstract or static or final; no member methods with implementation are allowed.
* Final member methods must not implement or override parent method.
* In case of abstract class, it should extend either another overlay abstract class or `java.lang.Object`.
* Abstract class should not declare constructor.

By default each abstract method of an overlay class is mapped to a corresponding method of JavaScript, i.e. when you
call a Java method, the JavaScript method of the same name is actually called.
Parameters are converted before invocation to JavaScript and return value is converted back to Java.

For example,

```java
public interface Node extends JSObject {
    void appendChild(Node newChild);

    Node cloneNode(boolean deep);

    //...
}
```


Accessing global object
-----------------------

To access the global object, you should call the
[JS.getGlobal()](http://teavm.org/javadoc/jso/0.3.x/org/teavm/jso/JS.html#getGlobal%28%29) method.
The returned value is [JSObject](http://teavm.org/javadoc/jso/0.3.x/org/teavm/jso/JSObject.html),
which has not much use.
Since in the browser global object is the `window` object, you may do the following:

```java
Window window = (Window)JS.getGlobal();
```

Where [Window](http://teavm.org/javadoc/dom/0.3.x/org/teavm/dom/browser/Window.html) is a part of the DOM library.

You can assume that this method has the following implementation:

```java
public final class JS {
    @JSBody(params = {}, script = "return window;")
    public static native JSObject getGlobal();
}
```


Wrapping properties
-------------------

To access JavaScript properties from Java, you should declare getter and setter methods, both optional.
Getters and setters must satisfy Java Beans naming conventions.
You also must annotate getters and setters with the
[@JSProperty](http://teavm.org/javadoc/jso/0.3.x/org/teavm/jso/JSProperty.html) annotation.
By default, these methods will access the JavaScript property with the corresponding name, but
you can define another property name in *@JSProperty*.

For example,

```java
public interface HTMLElement extends Element {
    @JSProperty
    String getTitle();

    @JSProperty()
    void setTitle(String title);

    //...
}
```


Final methods
-------------

You can embed your custom logic to existing JavaScript object by declaring `final` methods in overlay objects
declared via abstract classes.
These methods, however, have additional restriction: they should not override methods of a parent class or interface.
*Please, note that the current version of TeaVM does not validate this, so you violate this restriction on your
risk*. Future versions of TeaVM will check this rule properly.

Example:

```java
public abstract class HTMLElement implements JSObject {
    @JSProperty
    public abstract CSSStyleDeclaration getStyle();

    public final void hide() {
        getStyle().setProperty("display", "none");
    }

    public final void show() {
        getStyle().removeProperty("display");
    }
}
```

Also, you can declare `final native` methods. Rewrite our example this way:

```java
public abstract class HTMLElement implements JSObject {
    @JSBody(params = {}, script = "this.style.display = 'none';")
    public final native void hide();

    @JSBody(params = {}, script = "this.style.display = '';")
    public final native void show();
}
```


Static methods
--------------

Overlay classes can declare static methods, either with Java or JavaScript implementation.
Example:

```java
public abstract class JSArray<T extends JSObject> implements JSObject {
    @JSBody(params = { "size" }, script = "return new Array(size);")
    public static <S extends JSObject> native JSArray<S> create(int size);

    public static <S extends JSObject> JSArray<S> create(Collection<S> elements) {
        JSArray<S> array = create(elements.size());
        for (int i = 0; i < elements.size(); ++i) {
            array.set(i, elements.get(i));
        }
        return array;
    }
}
```


Wrapping constructors
---------------------

To call a JavaScript constructor, you should mark your method with the
[@JSConstructor](http://teavm.org/javadoc/jso/0.3.x/org/teavm/jso/JSConstructor.html) annotation.
With this annotation, TeaVM will invoke

```javascript
new obj.<methodName>()
```

instead of

```javascript
obj.<methodName>();
```

For example,

```java
public interface Window extends JSObject {
    @JSConstructor("XMLHttpRequest")
    XMLHttpRequest createXMLHttpRequest();

    //...
}
```


Wrapping indexers
-----------------

To access JavaScript objects as arrays or maps, you can declare indexer methods.
Indexer methods are either get indexers or set indexers.

* getter indexers take one parameter and return a non-void value;
* setter indexers take two parameters; first is index, second is value to set;

You are free to name your indexers as your want.

To tell TeaVM that method is either get or set indexer, you should annotate it with
[@JSIndexer](http://teavm.org/javadoc/jso/0.3.x/org/teavm/jso/JSIndexer.html).

For example,

```java
public interface Int8Array extends JSObject {
    @JSIndexer
    byte get(int index);

    @JSIndexer
    void set(int index, byte value);

    //...
}
```


Passing Java objects to JavaScript
----------------------------------

Some JavaScript APIs expect that you pass a callback object.
You can simply implement *JSObject* interfaces in Java and pass these implementations to JavaScript wrappers.
However, these implementation can only support method invocations, no properties, indexers and constructors.

For example, if you have

```java
public interface Element extends JSObject {
    //...

    void addEventListener(String type, EventListener listener);

    //...
}
public interface EventListener extends JSObject {
    void handleEvent(Event evt);
}
```

you can do the following:

```java
final Window window = (Window)JS.getGlobal();
Element element = window.getDocument().getElementById("my-elem");
element.addListener("click", new EventListener() {
    @Override
    public void handleEvent(Event evt) {
        window.alert(evt);
    }
});
```


Passing Java objects as JavaScript functions
--------------------------------------------

Often, JavaScript APIs expect you to pass a callback function.
This case is similar to passing as JavaScript objects, however you need to tell TeaVM to pass your
Java classes as JavaScript functions.
To do this, simply add the [@JSFunctor](http://teavm.org/javadoc/jso/0.3.x/org/teavm/jso/JSFunctor.html) annotation.
Functor interfaces must contain exactly one method.

For example,

```java
public interface Window extends JSGlobal {
    int setTimeout(TimerHandler handler, int delay);
}

@JSFunctor
public interface TimerHandler extends JSObject {
    void onTimer();
}
```


Conversion rules
----------------

JavaScript wrapper methods are limited to take and return the following *supported* types:

* `boolean`, `byte`, `short`, `int`, `float`, `double` which correspond to JavaScript numeric values.
* `java.lang.String` which corresponds to JavaScript `String` object.
* `T[]`, where T is a *supported* type, which corresponds to JavaScript array.
* interface or class that implements [JSObject](http://teavm.org/javadoc/jso/0.3.x/org/teavm/jso/JSObject.html).

Notice that TeaVM won't check types before passing, so you need to design your wrappers carefully,
so that no type violations occur in runtime.
If you really require some type checking or casting, please implement them in JavaScript.


Dynamic type casting
--------------------

TeaVM does not support `instanceof` operator with `JSObject`.
Please, use another mechanisms to determine actual type of your JavaScript wrappers.
For example, to get actual type of [Node](http://teavm.org/javadoc/dom/0.3.x/org/teavm/dom/core/Node.html),
use [getNodeType()](http://teavm.org/javadoc/dom/0.3.x/org/teavm/dom/core/Node.html#getNodeType%28%29) method
instead of `instanceof`.