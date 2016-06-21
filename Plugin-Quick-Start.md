#### What is a Wurm Assistant Plugin?

Wurm Assistant's core features are part of the application itself. You could just add another [[Area|Area]] to the source code itself and compile your own special version of Wurm Assistant.

However, there is also a special plugin loading system, which will runtime-load any DLL's from folders under:

[[Data Directory|Data Directory]]\\Plugins\\\*\\*.dll

This enables you to share your plugin with friends, without having to request a pull on the master github repository.

This guide will show you, how to create such a plugin.

#### Getting started

I'm assuming you have already obtained Visual Studio, cloned the repository, built and launched the app from the source code. 

There is a sample plugin available in the source, at *src\Apps\WurmAssistant\WurmAssistant3.Areas.SamplePlugin*

1. Build the plugin and then navigate to the bin folder, where the DLL and other files have been produced.
2. Copy these files to the plugins folder at Wurm Assistant [[Data Directory|Data Directory]], remember to put them into a nested folder called for example *SamplePlugin*.
3. Launch WurmAssistant3 project.
4. You should see a smiling and working sample plugin button in the toolbox.

#### New plugin, step by step

##### Create your plugin library

Your first step should be creation of a new C# Code Library. You don't need to follow any special convention to make it work, however I'd recommend stick the current one.

Current convention: 

1. Place the project under *src\\Apps\\WurmAssistant*\YourAreaName
2. Name it AldursLab.WurmAssistant3.Areas.YourAreaName and set default namespace to same value.

##### Reference WurmAssistant3.Contracts

WurmAssistant3.Contracts contains the types intended to be used across plugins, this includes essential interfaces, various utilities and api's of the core features, if available.

Reference this project.

##### Create your feature

The core of a plugin is a public class, which inherits IFeature (AldursLab.WurmAssistant3.Areas.Features.Contracts) and is decorated by the KernelBindAttribute. Kernel is able to find such classes in the assemblies. Afterwards, it creates a single instance of this class and "plugs" it into the toolbox as button.

Create such class and implement IFeature.

The IFeature has 5 simple members:

Show() - called when toolbox button is pressed.
Hide() - not used at the moment, reserved for future as a contract to hide the feature GUIs (eg. minimize).
Name - will be used as the tooltip of the button.
Icon - will be used as an icon of the button.
InitAsync() - this special method is called right after feature is plugged into toolbox. It can be used to "start" your feature asynchronously, without blocking the rest of Wurm Assistant. You can of course ignore this method (Just return a Task.FromResult(true)) and use your own preferred logic, eg. a timer.

Additionally, if you'd like your plugin to do something, while Wurm Assistant is closing, simply implement IDisposable.

##### Build your feature the way you see fit!

IFeature implementation is minimalistically everything you need from Wurm Assistant to run your plugin! You can use your preferred patterns and libraries to construct whatever you like!

However, Wurm Assistant comes with a few very useful tools to make your life much easier. Consider trying them!

#### Leveraging Dependency Injection

Under the hood, Wurm Assistant is powered by Ninject. 

#### Leveraging Wurm Assistant core components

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

Your objects should implement INotifyPropertyChanged, as been previously mentioned. This interface

##### ISoundManager

ISoundManager can be used to manage, choose and play sound files. For example, a ChooseSound() method will show a user dialog and return a sound chosen by user. Sounds are identified by GUID ID, so it's possible to persist them and reload on next launch.

##### IDisposable

While not part of Wurm Assistant API itself, IDisposable is smartly handled by Kernel and is a perfect way to run some "on application closing" code.

Kernel handles the order of disposing all references, so you are (mostly) safe to call any other API's within Dispose, those objects have not yet been cleaned up! Why "mostly"? I'm assuming you are only using constructor injection. For other kinds, your mileage may vary.