# Getting Started

## Installing Tulip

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

    modImplementation "com.github.TimeCubed:tulip-config-manager:a.b.c-x.y.z"
}
```
Replace the `a.b.c` part with the version you can selected.

(Small note: the current latest version as of writing this, 1.2.3, not only doesn't require a minecraft version, meaning you can remove the -x.y.z part, but it's also fully backwards compatible with the all previous versions, though the implementation of some methods has changed slightly, I've tried my best to keep things as compatible as possible)

Now, run `./gradlew build` in the project root if you're on Linux or if you're using Windows Powershell, or run `gradlew build` on Windows CMD.
You should now see that Gradle has downloaded the mod and remapped it.

Once Gradle finishes the build task, you're now ready to use Tulip!

## Using Tulip

Now that we have Tulip installed and added as a dependency, we can now use Tulip in an example mod project.
Before we continue, there is something to note: When you download a mod template, you can choose to split client and common resources, which makes it so servers don't crash if they accidentally have a client-only mod loaded. This tutorial's template will be using the split resources option, so you may have to do some extra stuff to get the same thing working without splitting resources.
I've made a project tree below to help explain (and provide references for) some of the things I'm going to be talking about.
```
path/to/project
|- src
|  |- client
|  |  |- java
|  |  |  |- me/example/mod
|  |  |  |  |- MainClient.java
|  |  |- resources
|  |  |  |- example.client.mixins.json
|  |- main
|  |  |- java
|  |  |  |- me/example/mod
|  |  |  |  |- MainServer.java
|  |  |- resources
|  |  |  |- fabric.mod.json
|  |  |  |- example.mixins.json
|- build.gradle
```
Of course, this isn't the full project structure you'd find if you downloaded a mod template from the fabric website, but I'm omitting all of the irrelevant files to this tutorial. Here, since we're splitting client and server resources, we have two separate entry points, those being MainClient.java and MainServer.java, which are the client entry points and server points respectively. Continuing on, move to your client entry point, or if you're not splitting resources, move to your common entry point (which would be the only file acting as an entry point).
```java
package me.example.mod;

import net.fabricmc.api.ClientModInitializer;

public class MainClient implements ClientModInitializer {
	@Override
	public void onInitializeClient() {

	}
}
```

In here, we will instantiate an instance of the TulipConfigManager class, like so:

```java
package me.example.mod;

import net.fabricmc.api.ClientModInitializer;
import io.github.timecubed.tulip.TulipConfigManager;

public class MainClient implements ClientModInitializer {
	public static TulipConfigManager tulipInstance = new TulipConfigManager("example-modid", false); // Create a new instance of the manager class

	@Override
	public void onInitializeClient() {

	}
}
```
Here, we're instantiating a new instance of the TulipConfigManager class, whose constructor takes two parameters, a string and a boolean. The string is used for 2 things: the first is just your mod id. This mod id will be the one used for your config file's name. Now for the second usage, I'll have to explain what the boolean's used for. Its internal name is `absolutePath`, and if it is true, then, instead of making a config file at the standard fabric config directory with your mod's id as the name, Tulip will use the string as a path to your config file. This allows you to make custom config directories, if you'd like to.

It's important to note that we made our instance of the class `public` and `static`. This is done so we can use the class outside of just the entry point class.

Now that we have our Tulip instance, we can add a couple of config values to it like so:
```java
package me.example.mod;

import net.fabricmc.api.ClientModInitializer;
import io.github.timecubed.tulip.TulipConfigManager; // import

public class MainClient implements ClientModInitializer {
	public static TulipConfigManager tulipInstance = new TulipConfigManager("example-modid", false);

	@Override
	public void onInitializeClient() {
		tulipInstance.setDefaultValue("example-property-name", 123);                // Integer Property
		tulipInstance.setDefaultValue("another-example-property", "example-value"); // String Property
	}
}
```

Before we continue, I'll have to explain what the `setDefaultValue()` method does first. First of all, it takes in two arguments. The first argument is simple to understand, it's simply the key (or the name) of the property you want to "save" (I'll explain why that's in quotes later). The second argument, though simple, is a little deeper. On a surface level, it's simply the value that you want to correspond to the key. Where it gets deeper, though, is the types. Internally, the mod uses a Property object to store all the info that a mod needs and can request at runtime. This property object can only store pairs of strings, one for the key, and one for the value, in key-value pairs. This means that you could *technically* store anything in it, as long as you can convert it to a string. Internally, Tulip simply calls `String.valueOf()` and passes the value object to it. If the value object is a primitive (or a `String`), there won't be too much to consider. But, if the value object is an instance of a custom class, one of two things will happen:

a) If the class overrides the default `Object.toString()` method, the class will be correctly stored in the property object, or

b) If the class does not override the default implementation, the value will be based on the class name and hash code, instead of representing any real data.

This is important to consider when you're trying to save complex classes. Later, I might add JSON and proper class serialization to counteract this, but for now the only real solution is to implement that class serialization (and subsequently, deserialization) on your own (I know, it's not very convenient, but I'm lazy).

Here's a point of divergence: In the current latest version, 1.2.2, you would use the `setDefaultValue()` method to, well, set the default value of a property as shown (useful in case Tulip can't find a config file matching the path given). Older versions, though, used to combine this functionality in the `saveProperty()` method (which for all intents and purposes, works in the exact same way as the `setDefaultValue()` method), where it would overwrite any values you put in after loading a config file, effectively serving the same purpose, but at the cost of being slightly more confusing.

Now that you know everything you need to know, we can move onto file loading. Before we get into the code, it's important to mention that there *is* a full list of methods, and what they do, over in [this wiki page](https://github.com/TimeCubed/tulip-config-manager/wiki/Tulip-Methods).

```java
@Override
public void onInitializeClient() {
	tulipInstance.saveProperty("example-property-name", 123);                // Integer Property
	tulipInstance.saveProperty("another-example-property", "example-value"); // String Property

	tulipInstance.load(); // Load Config
}
```

This method does three things, it loads the config file (and also all the separates all the data into key-value pairs), saves the config file, and does error handling. It doesn't take in any paramaters, since the config path was already specified when you instantiated the instance of the manager class earlier. Also, to elaborate more on the error handling part, Tulip, if it hasn't found a config file at the path you gave it, will create a new config file using the default values for each property we set earlier. It also saves the config file after loading in case there were any changes in your mod, or in Tulip itself. If you want to do your own error handling, or skip the other functionality, use `loadUnsafe()`, and surround it in a try-catch block to do whatever you want to do. Older versions might not have this functionality.

As of 1.2.2, you are also given a `loadWithoutSave()` method, to do exactly as what the method's name says.

Now that we have our properties loaded and we've finally finished the initialization step, let's try using these values for something. To get the value of a property, Tulip provides a large selection of methods to get values out of that internal properties object. Again, you can find these methods and their descriptions over [here](https://github.com/TimeCubed/tulip-config-manager/wiki/Tulip-Methods). Of these methods, we'll be using `getInteger()` and `getString()`, since we only have properties with integer and string types. Here's an example usage here in an example method that is in another class file named `ExampleClass.java` in `client/java/me/example/mod`:

```java
public class ExampleClass {
	public static void exampleMethod() {
		int value = MainClient.tulipInstance.getInteger("example-property-name");
		String anotherValue = MainClient.tulipInstance.getString("another-example-property");

		value += 42;

		anotherValue += "foo";

		MainClient.tulipInstance.saveProperty("example-property-name", value);
		MainClient.tulipInstance.saveProperty("another-example-property", anotherValue);
	}
}
```

Here, we're accessing our `tulipInstance` variable from within our new class file by using `MainClient.tulipInstance`. We're using the 2 methods I mentioned earlier, `getInteger()` and `getString()`, both of which take in a string value which is the property's key. We can now use these values for whatever we want to do with them. Keep in mind that changing the values of these new variables won't affect how they are internally, you will have to use the `saveProperty()` method later to actually set it.

Now that we've discussed setting, getting, and loading configs, let's talk about saving them. Saving config files is done through the `save()` method, which like the `load()` method, does two things: saving, and error handling. The `save()` method throws an IOException, in case it couldn't save the config for some reason (invalid path, file was already in use by another mod/app, etc.). You can, again, skip the error handling in case you want to do it on your own using the `saveUnsafe()` method. Something to note about older versions before the introduction of the two 'unsafe' methods is that the old `save()` and `load()` methods used to be the exact same as the newer unsafe ones. Here's a small example:

MainClient.java:
```
@Override
public void onInitializeClient() {
	tulipInstance.saveProperty("example-property-name", 123);                // Integer Property
	tulipInstance.saveProperty("another-example-property", "example-value"); // String Property

	tulipInstance.load(); // Load Config

	ExampleClass.exampleMethod(); // Modify Values

	tulipInstance.save(); // Save Config
}
```

# Making a Config Screen Class

In the past sections, we've installed Tulip and added it as a dependency, made a `tulipInstance` variable and used it to create several properties and loaded and saved data to and from our config file. But this isn't everything yet, we still haven't gotten any input from the player and didn't give them the ability to change these values we made. Here, I'm going to explain how to make a 'config screen' class and how to use it to give the player the ability to change our mod's config values.

## Making the Config Class

First, we need to make the config class. To do this, move into the directory which has your client entry point, and make a `ConfigScreen.java` file. You can change this name to whatever you want, but here I'll just have `ConfigScreen` be the name.
Here's an example of what it would look like:

```java
public class ConfigScreen extends Screen {
	private static MinecraftClient mc = MinecraftClient.getInstance();

	public ConfigScreen(Text title) {
		super(title);
	}

	@Override
	protected void init() {
		
	}

	@Override
	public void render(MatrixStack matrices, int mouseX, int mouseY, float delta) {
		super.render(matrices, mouseX, mouseY, delta);
	}
}
```

In this class, we have 2 main methods we will take a look at and use: `init()` and `render()`. These 2 methods will be what we use to control our config screen. Don't forget to make this class extend Minecraft's `Screen` class. We also have a `MinecraftClient` instance here which we will use to access some utility stuff in Minecraft like Minecraft's text renderer so we can render text on the screen.

In the `init()` method, we will add all of our Widgets that we want to render and use for input, and we'll use the `render()` method to render stuff like text only.

## Creating the first ButtonWidget

In Minecraft, there are a bunch of Widget classes that define all of the buttons you see in the in-game menus. These range from text widgets for string inputs, to button widgets, and slider widgets for constraining an integer value between some values. I'm only going to be showcasing the button and text widgets here, since they're somewhat common, but I highly recommend that you check out the other widgets, too.

For other widgets, all you need to do is call the constructor for that widget and pass in the arguments it needs. But, the `ButtonWidget` class follows the builder design pattern, which means that you can't access the constructor directly, but interact with it abstractly using a bunch of builder methods. Again, I'll only be covering the basic ones to get a button widget rendering on the screen, but I highly recommend you look into it a bit more to see what else it can do. Here's some example code:

```java
protected void init() {
	ButtonWidget exampleButton = ButtonWidget.builder(Text.of("example button text"), button -> {
		// some code to run when the button is clicked
	}).dimensions(this.width / 2 - 75, this.height / 2 - 35, 150, 20).build();
	this.addDrawableChild(exampleButton);
}
```

There's a lot to go through here in this small little code sample, but it'll be simple. First, the `builder()` method. It takes 2 arguments, a `Text` object representing the label on the button, and a lambda function, which is run whenever the button is pressed and is passed a reference to the `ButtonWidget` it's a part of, to do stuff like change the properties of the widget each time you click. The `Text` class is Minecraft's own proprietary class, but you can convert between strings and `Text` objects easily using `Text.of(string)`. 

After that's done, we just need to set the dimensions of the button. We do that using the `dimensions()` method. It takes in 4 arguments, all of which are integers. They are the x coordinate, y coordinate, the width and the height of the button respectively. I'm setting the x and y to `this.width / 2` and `this.height / 2 - 75` respectively to center the button in the middle of the screen (the `- 75` in the coordinates is there to account for the fact that the coordinates of a `ButtonWidget` actually specify the position of the top left corner, and not the center of the button, so I subtract half its height from its y coordinate. The other part, `- 35` in the x coordinate, is just a bit of math done for later, you'll see why it's there). Then we can call `build()` to finally get a working `ButtonWidget` instance.

Now, all that's left is to have Minecraft render our widget for us whenever the screen is being rendered. That's done by adding the widget as a 'drawable child', which is done by calling `this.addDrawableChild()`.

Another common type of widget used is `TextFieldWidget`. These represent text fields, or in other words, small dialog boxes you can put text into (hence, 'text field'). Here's some example code that makes one:

```java
protected void init() {
	/* ... */
	
	TextFieldWidget exampleTextField = new TextFieldWidget(mc.textRenderer, this.width / 2 - 75, this.height / 2 + 35, 150, 20, Text.of("intfield"));
	this.addDrawableChild(exampleTextField);
```

The constructor for a `TextFieldWidget` is as follows: `TextFieldWidget(TextRenderer textRenderer, int x, int y, int width, int height, Text text)`. The 
text renderer object is self explanatory, it's responsible for rendering text. Usually, you can just pass in `mc.textRenderer` (mc being the MinecraftClient object we got earlier) and forget about it, but you can venture into the world of text rendering and make your own, in case the default Minecraft font was getting too boring to look at, but be warned, it's sort of difficult. 

The other parameters are also somewhat self explanatory, they define the dimensions and position of our text widget (remember how I mentioned the `- 35` part? That was being done there to account for the text field widget, just a bit of math). I'm not sure what the purpose of the `Text` object at the end is for, it hasn't affected much at all, so I'll just leave the value at "intfield". It could be an ID of sorts.

Anyways, with that out of the way, we add the text field widget as a drawable child, to get it to render on the screen. Let's do another widget, this time a 'done' button that closes the screen when pressed. Here's some example code that does that for us:

```java
protected void init() {
	/* ... */

	ButtonWidget doneButton = ButtonWidget.builder(Text.of("Done"), button -> {
		mc.setScreen(null); // Close the screen
		String contents = exampleTextField.getText();

		try {
			int out = Integer.parseInt(contents);
		} catch (NumberFormatException e) {
			mc.player.sendMessage("The input you gave was not an integer!");
			return; // Don't update our property with the bad value
		}

		MainClient.tulipInstance.saveProperty("property", out);
		MainClient.tulipInstance.save(); // Save Config
	}).dimensions(this.width / 2, (int) (this.height / 1.1), 150, 20).build();
	this.addDrawableChild(doneButton);
}
```

So, let's go through this step by step. The 'done' button is the same as the other button we made before, the only difference is the lambda function. The lambda function simply closes the screen, takes the text from the widget we made earlier, and tries to parse it into an int. If it fails, it yells at the player for not properly formatting the text, and promptly exits before updating the property, so as to not corrupt it with a bad value. If it succeeds, though, it'll update the property, save the config, then return.

Now, what if we want to access our config screen? I usually use a custom command to open the screen, but there's a number of ways to do this like injecting into the options menu class and adding a button in there that opens the screen and many more creative solutions, but here I'll explain how to register a command and make it open our screen, as it's the simplest method. First, head into your client entry point. It's important to note that this is one of the things that *would* cause a server to crash if our example mod was loaded onto it, and also one of the reasons why splitting resources is sometimes a good idea (thought not strictly necessary in most cases). Then in the `onClientInitialize()` method, write these following lines:

```java
public void onClientInitialize() {
	/* ... */

	ClientCommandRegistrationCallback.EVENT.register(((dispatcher, registryAccess) ->
dispatcher.register(ClientCommandManager.literal("commandname").executes(context -> {
		mc.send() -> mc.setScreen(new ConfigScreen(Text.of("config"))));
		return 1;
	}))));
```

And as much as that seems like a ton of complicated stuff, it really isn't. The only part that matters here is the `executes(context -> {})` part, where the code in that function is run whenever your command is executed. In there, we use yet another lambda to open our screen, and then return 1 for success. And now if we run our command, we will see that our config screen pops up and we're finally done with making a config screen class.

And that's about it for making a config screen with Tulip. Thanks for using Tulip as your config API!
If you have any questions or are encountering any errors, make an issue on the issues page here, and I'll try my best to help you out.