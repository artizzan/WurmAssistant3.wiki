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