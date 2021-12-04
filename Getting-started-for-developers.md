Welcome to the lectureStudio wiki! This wiki gives you a short overview over the design concepts of this project. It is assumed that you have a basic understanding of Java programming elements.

## Getting started with the project management tool

lectureStudio is managed with the project management and comprehension tool [Apache Maven](https://maven.apache.org). It simplifies and standardizes the project creation process, increases reusability and does most of the build-related tasks. Maven is based on the concept of a project object model (POM) which you can define in `pom.xml` files.

This project comprises several modules. Each module contains code and data related to its context and has its own folder in the project's root directory. A module has its own `pom.xml` file which defines the dependencies for this module.

## Using an IDE

This section shows how to build, run and debug applications in an IDE. As an example, two IDEs - Eclipse and IntelliJ IDEA - are used for the steps to be executed.

### Importing the project

Clone with GIT or download as ZIP the project sources and import it into your IDE.

#### Import to Eclipse
1. File → Import...
2. Maven → Existing Maven Projects, press _Next_.
3. Select the path to the cloned or extracted archive folder named _lectureStudio_ and click _Finish_.

#### Import to IntelliJ IDEA
1. File → Open...
2. Select the path to the cloned or extracted archive folder named _lectureStudio_.

### Run as a Java Application

After the project is opened in your IDE and all dependencies have been resolved there are several ways to run applications. The preferred way is to run the application in question as a _Java Application_.

* To run **lecturePresenter** expand the module `lect-presenter-swing` in the Package/Project Explorer within your IDE and navigate to the package `org.lecturestudio.presenter.swing`. The entry point of lecturePresenter is the `PresenterApplication` class.
* To run **lectureEditor** expand the module `lect-editor-fx` in the Package/Project Explorer within your IDE and navigate to the package `org.lecturestudio.editor.javafx`. The entry point of lectureEditor is the `EditorFxApplication` class.

##### Run in Eclipse
1. Right-click on the `PresenterApplication`/`EditorFxApplication` class in Package Explorer and select in the context menu `Run As → Run Configurations...`
2. Select the tab _(x)= Arguments_.
3. Add Java library path to _VM arguments_:<br>
`-Djava.library.path=lib/native/{OS}-x86_64` where you replace `{OS}` with one of these entries `linux, maxosx, windows` depending on the operating system on which you are running your IDE.
4. Under _Working directory_ select _Other_ and navigate to the root project folder of lectureStudio, e.g. `D:\lectureStudio` or `/home/user/lectureStudio`.
5. Finally click _Run_.

##### Run in IntelliJ IDEA

1. Right-click on the `PresenterApplication`/`EditorFxApplication` class in Project Explorer and select in the context menu `Modify Run Configuration...`
2. Add Java library path to _VM options_:<br>
`-Djava.library.path=lib/native/{OS}-x86_64` where you replace `{OS}` with one of these entries `linux, maxosx, windows` depending on the operating system on which you are running your IDE.
3. Click on `Modify options` and make sure `Do not build before run` is not selected.<br>
Optionally disable `Specify classes and packages` under Code Coverage.
5. Finally click on _Apply_ and then _Run_.

## GUI Applications

Currently, there are three GUI applications:
* lecturePresenter: presenting, recording and/or streaming of lectures.
* lectureEditor: post-processing and export to commonly used video formats of recorded presentations.
* lecturePlayer *(obsolete)*: playback of recorded and receiving streamed presentations.

A GUI application consists of several modules. Let's take for example the lecturePresenter application. The stable version is based on the Java Swing GUI widget toolkit. In the following, we will only consider the Swing version exemplary. As you can see, there are three modules having *'presenter'* in the module name.

* lect-presenter-api: specifies and implements the common logic to perform tasks for presenting, recording and/or streaming of lectures.
* lect-presenter-swing: implements only the user interface based on the Swing toolkit.
* lect-presenter-fx: implements only the user interface based on the newer JavaFX GUI toolkit.

Separation of concerns is fundamental when building an application. Each module addresses a separate concern. A common design pattern to achieve this is the Model-View-Controller (MVC) or the Model-View-Presenter (MVP) pattern. In a nutshell, the `Model` encapsulates the data/state, the `View` encapsulates the UI and the `Controller/Presenter` are the main driver of the application.

All GUI applications implemented within lectureStudio utilize the MVP pattern. Although MVP is a derivation of MVC, they do have their slight differences. In MVP, the Presenter contains the UI logic for the View. All invocations from the View delegate directly to the Presenter. The Presenter is also decoupled directly from the View and talks to it through an interface. This allows mocking of the View in a unit test. The View is as simple as possible and contains almost zero logic. 

Furthermore, our implementation utilizes the *Passive View* variation of MVP. The View and Model are completely shielded from one another. The Model may raise events, but the Presenter subscribes to them for updating the View. For this the View exposes setter methods that the Presenter uses to set the data.

The pros of this approach are: we provide maximum testability surface and a clean separation of the View and Model. One disadvantage is that we are doing all the data binding ourselves (all the setter properties) which results in more work.

### Brief overview over the *lecturePresenter* implementation

#### Module lect-presenter-api

The packages related to the MVP pattern are:

* `org.lecturestudio.presenter.api.model`: contains Model classes.
* `org.lecturestudio.presenter.api.view`: contains all View interfaces.
* `org.lecturestudio.presenter.api.presenter`: contains all Presenters.

The application state is being managed through the `PresenterContext` which extends the `ApplicationContext`. The `ApplicationContext` contains all required objects necessary to run an application:

* The `Configuration` contains all settings related to the specific application context.
* The `Dictionary` is used to retrieve translated text in accordance with the language setting.
* The `EventBus` to communicate with decoupled objects via the publish/subscribe messaging.

#### Module lect-presenter-swing

The most important packages are:

* `org.lecturestudio.presenter.swing`: contains the `PresenterApplication` class which is the entry point of the application.
* `org.lecturestudio.presenter.swing.view`: contains all Swing View implementations related to the MVP pattern.

The `resource/views` directory contains all view definitions which in turn have their own directory. The UI of a Swing View is defined in XML format that enables you to compose layouts in a fashion similar to JavaFX. For that we use the [SwiX<sup>ml</sup>](http://swixml.org) GUI generating engine. Each implemented View has its own directory with the name of the view. If a view has to show translated text, the directory also contains files with translations only related to this specific view.

Let's take the `AboutView` as an example. The directory is named `about` and contains the following files that also have the prefix `about`:
* about.xml: the defined layout of the view in XML format.
* about_de_DE.properties: used text in the view translated into German.
* about_en_US.properties: used text in the view translated into English.

Now, let's take a look at the implementing class.

```Java
@SwingView(name = "about")                      (1)
public class SwingAboutView extends ContentPane implements AboutView {

    private JLabel versionLabel;                (2)

    ...

    @Override
    public void setAppVersion(String version) {
        SwingUtils.invoke(() -> {               (3)
            versionLabel.setText(version);
        });
    }

    @ViewPostConstruct                          (4)
    private void initialize() {
        ...
    }
}
```

1. The annotation `@SwingView(name = "about")` is required in order to use the approach with Swing XML views described above. The name value of this annotation is `about` which points to the directory with the defined UI layout in XML format and translation files.
2. The automatically injected JLabel reference which has the ID *versionLabel* in the XML layout. You don't have to create and assign this member variable.
3. Modify the Swing UI state only in the Swing Event Dispatching Thread (EDT).
4. The method annotation `@ViewPostConstruct` is optional and can be used to initialize the view after it has been created.

## Design Concepts

### EventBus
Many classes, e.g. the Presenter classes of the MVP pattern, utilize the EventBus which allows publish-subscribe communication between components. The EventBus helps with loose coupling the components without requiring the components to be aware of each other. Another aspect of its use is that it allows for better testability and flexibility.

Utilizing this pattern introduces three actors: the EventBus, the Publishers (event creators) and the Subscribers (event processors). The Publishers are responsible for emitting the events which are then passed on to the EventBus. These events are sent to all Subscribers that have subscribed to that specific event. Subscribers process the event data with their own logic.

#### Accessing the EventBus
As previously mentioned, the `ApplicationContext` contains all required objects necessary to run an application and with it the EventBus. Since each application has its own `ApplicationContext` injected, you can retrieve the EventBus from it any time by calling `getEventBus()`.

#### Subscribing to events

Create a handler method to receive specific events. The method has to be `public` and annotated with `@Subscribe`.

```Java
public class EventHandler {

    EventHandler(ApplicationContext context) {
        // Subscribe to an event by registering this class on the EventBus.
        context.getEventBus().register(this);
    }

    @Subscribe
    public void onCustomEvent(CustomEvent event) {
       // Process event...
    }
}
```

#### Posting events
Create a custom event that shall be published.

```Java
public class CustomEvent {
    // Any required members.

    // Constructors, Getters and Setters.
}

// Somewhere in a component.
context.getEventBus().post(new CustomEvent());
```

### Dependency Injection
Dependency Injection (DI) is a design pattern that facilitates the resolving of dependencies for objects. Typically, each object manages its own dependencies on other objects or resources. With the help of DI, the task of object management is transferred to a central component. This project uses [Google Guice](https://github.com/google/guice) as its DI framework that takes over the task of object management.

Guice supports the standard types of injections. To inject objects, the annotation `@Inject` has to be used with any injection type.

1. Field Injection

```Java
public class CustomClass {

    @Inject
    ApplicationContext context;

}
```

2. Method Injection

```Java
public class CustomClass {

    @Inject
    public void setApplicationContext(ApplicationContext context) {
        this.context = context;
    }

}
```

3. Constructor Injection

```Java
public class CustomClass {

    @Inject
    CustomClass(ApplicationContext context) {
        this.context = context;
    }

}
```

This project primarily uses Constructor Injection as it gives a clear view on what is really required to run the specific component.

#### Scopes

By default, a new instance of an object is created each time it is injected. This behaviour is configurable via scopes. Instances of an object can be reused for the lifetime of the application.

Guice comes with a built-in `@Singleton` scope that reuses the same instance during the lifetime of an application.

### The Executable Interface

The `Executable` interface provides a consistent mechanism for executable components managed by life cycle methods. Life cycle methods are: `init()`, `start()`, `suspend()`, `stop()` and `destroy()`. Besides the actual logic, an executable component also consists of a state machine that controls the transitions between states whenever a life cycle method is invoked. The current state can be monitored by observing the `ExecutableState`. There is an abstract class, the `ExecutableBase`, that implements the default logic for the state machine of an executable component.

Extending the `ExecutableBase` class comes in handy whenever your component requires at least starting and stopping it. Further, the executable component will strictly transition to the next possible valid state in order to protect the internal state of your implemented logic. Trying to transition into an invalid state will throw an `ExecutableException`. This allows to create robust components that all have a unified interface and are easier to manage through life cycle methods.
