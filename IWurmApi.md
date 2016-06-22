Requires reference to WurmApi project.

By far the most useful service within the core toolkit. Use WurmApi to do things like querying game logs, observing new log events or getting some info about game characters (like current server or skill levels).

IWurmApi is the only service, that's guaranteed to be thread safe. Furthermore, **all** events on the API are automatically marshalled to the gui thread, handling them will not block WurmApi, throwing exceptions from them will not crash WurmApi. Api is also decently documented, so feel free to explore. Api has a big suite of tests, which help ensure it works as expected.