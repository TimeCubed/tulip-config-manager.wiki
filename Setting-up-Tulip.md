To get started with using Tulip, you will have to include it in your mod.
To do this is quite easy, simply go to the [Tulip Config Manager Modrinth page](https://modrinth.com/mod/tulip), and pick a release from there. Make sure that you pick the correct version (e.g. if you're making a mod for 1.19, use the versions with -1.19 in them). Once you have your version, go into your mod's `build.gradle` file. Once inside, add the following line to the repositories section:
```
repositories {
    // ...
    
    maven { url 'https://jitpack.io }
}
```
This mod uses the JitPack package repository manager to distribute its versions.
Now, after adding the line, we can now use `modImplementation` to actually add the mod as a dependency.
To do so, go to the `dependencies` section of your `build.gradle` file and add the following line:
```
dependencies {
    // other dependencies

    modImplementation "com.github.TimeCubed:tulip-config-manager:a.b.c-mc.version"
}
```
Replace the `a.b.c-mc.version` part with the version you can selected (make sure to switch the seperator between the versions is a -)
Now, run `./gradlew build` in the project root if you're on Linux, or run `gradlew build` on Windows CMD.
You should now see that Gradle has downloaded the mod and remapped it.

Once Gradle finishes the build task, you're now ready to use Tulip!
