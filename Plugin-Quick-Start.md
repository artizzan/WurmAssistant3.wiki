#### What is a Wurm Assistant Plugin?

Wurm Assistant's core features are part of the application itself. So you could just add another [[Area|Area]] to the source code and compile your own special version of Wurm Assistant.

However, there is also a special plugin loading system, which will runtime-load any DLL's from folders under:

[[Data Directory|Data Directory]]\\Plugins\\\*\\*.dll

This enables you to share your plugin, without having to request a pull on the master github repository.

This guide will show you, how to create such a plugin and how to leverage some handy services provided by the core Wurm Assistant.

#### Getting started

Assuming you have already obtained Visual Studio, cloned the repository, successfully built and launched the app from the source code. 

Easiest way is by example. There is a sample plugin available within the source, at *src\Apps\WurmAssistant\WurmAssistant3.Areas.SamplePlugin*

1. Build the plugin and then navigate to the bin folder, where the DLL and other files have been produced.
2. Copy these files to the plugins folder at Wurm Assistant [[Data Directory|Data Directory]], remember to put them into a nested folder called for example *SamplePlugin*.
3. Launch WurmAssistant3 project.
4. You should see a smiling and working sample plugin button in the toolbox.

#### New plugin, step by step

##### Create your plugin library

Your first step should be creation of a new C# Code Library. You don't need to follow any special convention to make it work, except to put it under *src\\Apps\\WurmAssistant\\YourAreaName*. Also try to give this assembly some unique name and default namespace, to avoid potential conflicts.

##### Reference WurmAssistant3.Contracts

WurmAssistant3.Contracts contains the types intended to be used across plugins, this includes essential interfaces, various utilities and api's of the core features, if available.

##### Create your feature

The core of a plugin is a public class, which inherits IFeature (AldursLab.WurmAssistant3.Areas.Features.Contracts) and is decorated by the KernelBindAttribute. Kernel is able to find such classes in the assemblies. Afterwards, it creates a single instance of this class and "plugs" it into the toolbox as button.

Create such class and implement IFeature.

The IFeature has 5 simple members:

Show() - called when toolbox button is pressed.
Hide() - not used at the moment, reserved for future as a contract to hide the feature GUIs (eg. minimize).
Name - will be used as the tooltip of the button.
Icon - will be used as an icon of the button.
InitAsync() - this special method is called right after feature is plugged into toolbox. It can be used to "start" your feature asynchronously, without blocking the rest of Wurm Assistant. You can of course ignore this method (Just return a Task.FromResult(true)) and use your own preferred logic, eg. a timer.

Additionally, if you'd like your plugin to do some cleanup on Wurm Assistant closing, simply implement IDisposable. Dispose() will be called for you, in a smart way.

You can have multiple features within one plugin.

##### Build your feature the way you see fit!

IFeature implementation is minimalistically everything you need from Wurm Assistant to run your plugin! You can use your preferred patterns and libraries to construct whatever you like!

However, Wurm Assistant comes with a few very useful tools to make your life much easier. Consider trying them!

#### Avoiding some major headaches

* Be sure to use nuget packages at the same version, as the rest of the app.
* Access core interfaces from GUI thread only, they are not thread safe (except if clearly stated so!).
* Delegate large chunks of work or web requests, to threadpool tasks or use async methods. Blocking GUI thread will block entire Wurm Assistant!
* Your plugin should never directly reference WurmAssistant project.
* You can use WinForms and WPF, other Gui frameworks may work but are not directly supported.

#### Leveraging Dependency Injection

Under the hood, Wurm Assistant is powered by Ninject. If you are familiar with dependency injection, you can leverage this. There is a convention in place, which will register into the kernel all types decorated with KernelBindAttribute. Binding can be further customized with KernelHint.

3 basic customizations are in place:

* KernelHint.Transient - default binding, every time a type is requested, a new object is created.
* KernelHint.Singleton - Kernel will create just one instance and inject it into all requestors.
* KernelHint.FactoryProxy - intended for interfaces, registers them using Ninject.Extensions.Factory convention. If you need to create a bound type at runtime, on demand etc., this is one of the better ways.

Kernel will bind the decorated class, it's base classes (including abstract) and all implemented interfaces. Furthermore, each binding is named with FullName of the class type, so you can bind many classes to same interface, then inject specific implementations of your choice to specific classes, by using NamedAttribute (from Ninject library) on a constructor param.

However, you are not in any way forced to stick with these conventions. IAreaConfig (described below) can be used to customize your bindings as you see fit.

#### Leveraging Wurm Assistant core components

1. [[IAreaConfig|IAreaConfig]]
1. [[IWurmApi|IWurmApi]]
1. [[IWurmAssistantDataDirectory|IWurmAssistantDataDirectory]]
1. [[IPersistentContextProvider|IPersistentContextProvider]]
1. [[ISoundManager|ISoundManager]]
1. [[Caliburn Micro|Caliburn Micro]]
1. [[IMessageBus|IMessageBus]]
1. [[IDisposable|IDisposable]]

##### IAreaConfig

Requires reference to Kernel nuget.

If you're a fan of dependency injection, by creating a public class anywhere within your plugin and making it implement IAreaConfig, you can customize Kernel bindings as you see fit. You get access to the complete IKernel. However keep in mind, execution of IAreaConfigs is completely arbitrary, so stick to Bind() and avoid Get().

##### IWurmApi

Requires reference to WurmApi project.

By far the most useful service within the core toolkit. Use WurmApi to do things like querying game logs, observing new log events or getting some info about game characters (like current server or skill levels).

IWurmApi is the only service, that's guaranteed to be thread safe. Furthermore, **all** events on the API are automatically marshalled to the gui thread, handling them will not block WurmApi, throwing exceptions from them will not crash WurmApi. Api is also decently documented, so feel free to explore. Api has a big suite of tests, which help ensure it works as expected.

##### IWurmAssistantDataDirectory

This simple interface will return a root data folder path (full path) for Wurm Assistant. If you need some file system space for your plugin data, start here. It is recommended to put any custom data into *[[Data Directory|Data Directory]]\PluginData\\YourPluginName\\[random Id]\\* to avoid potential path clashes with other plugins.

##### IPersistentContextProvider

If you'd like, Wurm Assistant comes with it's own no-sql persistence solution. This solution has following advantages:

* Auto saving changes in your model (can be disabled and manually controlled).
* Automatic change tracking via INotifyPropertyChanged, INotifyCollectionChanged, including on arbitrarily deep object trees (consult [Notify](https://github.com/buunguyen/notify) for full support reference).
* Resilient to system crashes.
* Uses simple and powerful Json.Net for serializing arbitrarily complex classes.

It also has a few disadvantages:

* It's in-memory, all data is constantly loaded and only periodically persisted.
* Auto saving is done on GUI thread, modifications to the same object from other threads are thus not thread safe, even if you fully synchronize the object itself. You can however use lock-free consistency approaches.
* It is different from [insert your favorite persistence solution]. ;) 

How to use it?

IPersistentContextProvider can be used to create an IPersistentContext for your plugin. This context can then create named collections, which themselves can hold individual persisted objects of your class definition.

Note that IPersistentContextProvider of any particular name, can only be created once (it's a sanity-check). It is thus recommended to create a new class, marked with [KernelBind(BindingHint.Singleton)]. This class should be constructor injected with IPersistentContextProvider and serve as your manager (context) of all persistent data. A good example of this is MainDataContext (AldursLab.WurmAssistant3.Areas.Main.Data). Other areas may also have been refactored to use this approach.

Your objects should implement INotifyPropertyChanged, as been previously mentioned. This interface is tracked by autosaver, any change will schedule the object to be saved on next window (defaults to 15 second intervals). Actual values of properties are not being read, so it does not matter how the event is triggered from within. However, implementing the interface correctly may help with, for example, databinding to the GUI.

##### ISoundManager

ISoundManager can be used to manage, choose and play sound files. For example, a ChooseSound() method will show a user dialog and return a sound chosen by user. Sounds are identified by GUID ID, so it's possible to persist them and reload on next launch.

##### Caliburn Micro MVVM Framework

todo

##### IMessageBus

todo

##### IDisposable

While not part of Wurm Assistant API itself, IDisposable is smartly handled by Kernel and is a perfect way to run some "on application closing" code.

Kernel handles the order of disposing all references, so you are (mostly) safe to call any other API's within Dispose, those objects have not yet been cleaned up! Why "mostly"? I'm assuming you are only using constructor injection. For other kinds, your mileage may vary.

-- under construction --

#### Need more info?

This documentation, as well as plugin support, is far from complete. If you feel something is missing, let me know and it will be improved!