Requires reference to Ninject nuget.

If you're a fan of dependency injection, by creating a public class anywhere within your plugin and making it implement IAreaConfig, you can customize Kernel bindings as you see fit. You get access to the complete IKernel. However keep in mind, execution of IAreaConfigs is completely arbitrary, so stick to Bind() and avoid Get().