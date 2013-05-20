h1. CODE STATE

When osgi services are registered Kill Bill adds a wrapper to set the context class loader to the felix bundle one before making the call:
* So when entering the plugin from Kill Bill through an API registered by the plugin, we have the correct context classloader; that is the ClassLoader of the plugin (not the AppClassLoader)
* But when entering the plugin for instance by processing an ExtBusEvent, the context classloader will be set to the AppClassLoader 

h1. Issues with Classloaders

Two different issues:
1. Being able to load the class which follows the 'Overall search order' -- see [osgi core spec page 52](http://www.osgi.org/download/r4v41/r4.core.pdf). To summarize -- and simplify -- the spec says to first look  in the Import-Export packages before looking into Bundle package.

2. Having the right class
If step 1 occurs, code might just work until we decide to for instance compare 2 objects or verifyinbg if an object is assignable from an interface,... and then if we picked wrong classloader, things break, because two classes will be equals if their classloader is the same.


h1. EXPERIMENTS:


h2. Details:

The jruby pom contains the following:
* killbill-api (scope compile)
* Inport (all the exports from system bundle, that is all api packages pretty much)

Note that in theory we should have the killbill-api artifact set as 'provided' so it is not part of the bundle jar and we rely solely on the import-export mechanism; however the jruby code needs the class when loading the classes and this is why we need it-- and we are lucky that OSGI spec says that we first use Import_export mechanism before we look into the bundle jar.

h2. Experiments

When making an API call (for instance  getAccountById) from a plugin API call (for instance Payment PluginApi:
* Context argument cal set to JrubyClassLoader  < FelixClassLoader 
* Thread context class loader set to FelixClassLoader

=> Works fine

When making an API call (for instance  getAccountById) from the handling of an ExtBusEvent:
* Context argument cal set to AppClassLoader
* Thread context class loader set to AppClassLoader

=> Seems to work fine

More to be followed...