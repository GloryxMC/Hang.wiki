As you may know, in Debug Mode (with IntelliJ IDEA) you can reload classes and your mod's resources.
But HOCON language files are static resources and they aren't loaded as JSON language files do.

In attempt to implement F3+T reload support (mixin into SimpleReloadableResourceManager) for Hang in my Skyblock mod, I couldn't get it working.