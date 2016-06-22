Requires reference to Ninject nuget.

You can use this class to fully customize your Kernel bindings.

Create a public class within your plugin and make it implement this interface. You now have access to the complete IKernel service! However keep in mind one caveat: execution of IAreaConfigs is completely arbitrary, so stick to Bind() and avoid Get().

See Ninject docs for details.