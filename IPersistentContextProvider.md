Wurm Assistant comes with it's own no-sql persistence solution. You are in no way forced to use it, but you may find it useful for your needs and simple to get "just working".

This solution has following advantages:

* Auto saving changes in your model (this feature can be disabled and controlled manually).
* Automatic change tracking via INotifyPropertyChanged, INotifyCollectionChanged, including on arbitrarily deep object trees (consult [Notify](https://github.com/buunguyen/notify) for full support reference).
* Despite using plain files, resilient to system crashes (tested).
* Uses the simple and powerful Json.Net for serializing arbitrarily complex classes. But you can plug in your own preferred serializer.

It also has a few disadvantages:

* Once an object is loaded, it stays in memory until app is closed. It is periodically persisted, but currently there is no way to unload it (can be added if needed).
* Auto saving is done on GUI thread, modifications to the same object from other threads are thus not thread safe, even if you fully synchronize the object itself. You can however use lock-free consistency approaches (like ref-swap).
* It is different from [insert your favorite persistence solution]. ;) 

How to use it?

IPersistentContextProvider can be used to create an IPersistentContext for your plugin. This context can then create named collections, which themselves can hold individual persisted objects of your chosen class definitions.

Note that IPersistentContext of any particular name, can only be provided once (it's a sanity-check measure). It is thus recommended to create a new class, marked with [KernelBind(BindingHint.Singleton)]. This class should be constructor injected with IPersistentContextProvider and serve as your manager (context) of all persistent data. A good and simple example of this is MainDataContext (AldursLab.WurmAssistant3.Areas.Main.Data). Other areas may also have been refactored to use this approach, so feel free to explore.

To leverage change tracking, your objects should implement INotifyPropertyChanged and your member collections: INotifyCollectionChanged. These interfaces are tracked by autosaver, any change of any member will schedule the object to be saved on next saving window (defaults to 15 second intervals). Actual values of properties are not being read, so it does not matter how the event is triggered from within. However, implementing the interface correctly may help with, for example, databinding to the GUI.

That's it!