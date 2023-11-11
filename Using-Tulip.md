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

    modImplementation "com.github.TimeCubed:tulip-config-manager:a.b.c"
}
```
Replace the `a.b.c` part with the version you can selected (make sure to switch the seperator between the versions is a -)
Note: The newest Tulip version does not require a version anymore, and you should be using the latest version for your mods.
The newest version is backwards compatible with all previous versions, so there's no worry in updating (unless you've been using Tulip 1.0 and such).
Now, run `./gradlew build` in the project root if you're on Linux, or run `gradlew build` on Windows CMD.
You should now see that Gradle has downloaded the mod and remapped it.

Once Gradle finishes the build task, you're now ready to use Tulip!

## Using Tulip

Now that we have Tulip installed and added as a dependency, we can now use Tulip to make a simple example config.
First, if your mod template is splitting the client and common resources, go into the client main class, otherwise go into your main class
To help you understand what I'm referencing in this section, this will be our example project's structure:
```
mod_name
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
Of course, this isn't the full project structure you'd find if you downloaded a mod template from the fabric website, but I'm omitting all of the irrelevant files to this tutorial. MainClient.java is the client entry point for our mod, and MainServer.java is the common entry point.
Now, head into your mod's equivalent to the MainClient.java class and it should look something like this:
```java
package me.example.mod;

import net.fabricmc.api.ClientModInitializer;

public class MainClient implements ClientModInitializer {
	@Override
	public void onInitializeClient() {

	}
}
```
In here, we will instantiate an instance of the TulipConfigManager class like so:
```java
package me.example.mod;

import net.fabricmc.api.ClientModInitializer;
import io.github.timecubed.tulip.TulipConfigManager;

public class MainClient implements ClientModInitializer {
	public static TulipConfigManager tulipInstance = new TulipConfigManager("example-modid", false); // addition

	@Override
	public void onInitializeClient() {

	}
}
```
Here, we're instantiating the variable `tulipInstance` of type `TulipConfigManager` to a new instance with 2 parameters, a string and a boolean. The string is used for 2 things, the first is just your mod id. This mod id will be the one used for your config file's name. Now for the second usage, I'll have to explain what the boolean's used for. Its internal name is `absolutePath` and if it is true, then the mod will instead of making a config file at the standard fabric config directory with your mod's id as the name, it will instead use the string as a path to your config file. This is so to allow modders to make a custom directory for their mod's config. Don't forget to import the class.
Now that we have our Tulip instance, we can add a couple of config values to it like so:
```java
package me.example.mod;

import net.fabricmc.api.ClientModInitializer;
import io.github.timecubed.tulip.TulipConfigManager; // import

public class MainClient implements ClientModInitializer {
	public static TulipConfigManager tulipInstance = new TulipConfigManager("example-modid", false);

	@Override
	public void onInitializeClient() {
		tulipInstance.saveProperty("example-property-name", 123);                // additions
		tulipInstance.saveProperty("another-example-property", "example-value"); // additions
	}
}
```
Here, we're using the `saveProperty()` method to, well, save properties. It's used to save values into an internal `Properties`-type variable that will store all of our config data. This method takes in 2 parameters, a string that's used as the key (or name) of your property, and a value. This can be any type of value, so long as it's not a class or a custom type (e.g. primitive types only). Now, when our mod initializes, Tulip will save these values to the internal `properties` variable, and at this point we can't do much with them. At this point in time, initializing these values is just used to set default values in case Tulip can't load the config file. To actually allow these values to be, well, not default values, we have to first make sure we loaded our config file in case there was one already. To do this, we can use the `load()` method. There is a full list of methods in [this page](https://github.com/TimeCubed/tulip-config-manager/wiki/Tulip-Methods) that you can explore to find methods that you might want to use. Here's an example usage of the `load()` method:
```java
@Override
public void onInitializeClient() {
	tulipInstance.saveProperty("example-property-name", 123);
	tulipInstance.saveProperty("another-example-property", "example-value");

	// Load values
	tulipInstance.load(); // addition
}
```
This method doesn't take in any parameters, and will load all the values in the config file into the internal properties variable to be used later.
So to recap here, we saved a couple of example properties and we've now loaded some values from our config file (which may or may not exist at this point, but Tulip already handles cases like that).
Now, we might want to modify these values or use them for something. To do this, there's a large selection of methods to get values out of the internal properties variable, and again you can check them out in [this page](https://github.com/TimeCubed/tulip-config-manager/wiki/Tulip-Methods). Here I'll be using the `getInteger()` and `getString()` methods, keeping in mind that our first property was of an int type, and the second was of a string type. Here's an example usage here in an example method that is in another class file named `ExampleClass.java` in `client/java/me/example/mod` (and this is why we made the tulipInstance variable `public` and `static`):
```java
public class ExampleClass {
	public void exampleMethod() {
		int value = MainClient.tulipInstance.getInteger("example-property-name");
		String anotherValue = MainClient.tulipInstance.getString("another-example-property");
	}
}
```
Here, we're accessing our `tulipInstance` variable from within our new class file by using `MainClient.tulipInstance`. We're using the 2 methods I mentioned earlier, `getInteger()` and `getString()`, both of which take in a string value which is the property's name I mentioned earlier too. We can now use these values for whatever we want to do with them. You can also now use the `saveProperty()` method again later to set these values to something else, but make sure that after you save them you also save the config file with the new values, so as to not cause a desync between the internal mod values and the config file.

# Making a Config Screen Class

In the past sections, we've installed Tulip and added it as a dependency, made a `tulipInstance` variable and used it to create several properties and loaded and saved data to and from our config file. But this isn't the full experience yet, we still haven't gotten any input from the player and didn't give them the ability to change these values we made. Here, I'm going to explain how to make a config class and how to use it to give the player the ability to change our mod's config values.

## Making the Config Class

First, we need to make the config class. To do this, head into the client entry point directory (or basically the directory where your MainClient class is stored), and make a `ConfigScreen.java` file. You can change this name to whatever you want, but here I'll just be using `ConfigScreen` as the name.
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
In this class, we have 2 main methods we will take a look at and use: `init()` and `render()`. These 2 methods will be what we use to control our config screen. Don't forget to make this class extend Minecraft's `Screen` class too. We also have a `MinecraftClient` instance here which we will use to access some utility stuff in Minecraft like Minecraft's text renderer for, well, rendering text.
In the `init()` method, we will add all of our Widgets that we want to render and use for input, and we'll use the `render()` method to render stuff like text only.

## Creating the first ButtonWidget

In Minecraft, there are a bunch of Widget classes that define all of the buttons you see in option menus in-game. These range from text widgets for inputting strings to button widgets and slider widgets for constraining an integer value between some values. I highly encourage you to explore these different widgets on your own, but here I'll be explaining the most confusing one to make, which is the `ButtonWidget`.
For most widgets, all you have to do is just call some constructor and pass in some parameters and it will return you a new instance with those parameters, but for `ButtonWidgets` specifically you have to use the `builder()` method to build a new `ButtonWidget`. So, in our config class's `init()` method, we will make a new ButtonWidget, and I'll explain how it works. Here's an example:
```java
protected void init() {
	ButtonWidget exampleButton = ButtonWidget.builder(Text.of("example button text"), button -> {
		// some code to run when the button is clicked
	}).dimensions(this.width / 2, this.height / 2 - 75, 150, 20).build();
	this.addDrawableChild(exampleButton);
}
```
So there's a ton to go through. Firstly, the `builder()` method. It takes in 2 parameters, a `Text` object and a lambda function to run when the button's clicked. The `Text` object is used to display some string onto the button (e.g. if you wanted the button to say "hello" on it, you would use a `Text` object with a value "hello"). You can convert strings into `Text` objects by using the `Text.of()` method to convert them. Second, the lambda function is run every time the player clicks the button. The `button` parameter is the button you're making right now, so if you wanted the button text to change or something when the button's clicked, you can access it and change the message. Next is the `dimensions()` method. Its parameters are: `int x, int y, int width, int height`. Here I'm setting x and y to `this.width / 2 - 75` and `this.height / 2` respectively to center the button on the screen. Keep in mind that if you want to center a button you need to change the '75' to be half your button's width. Keep in mind that in Java, higher Y values go downwards, while lower ones go up, and higher X values go toward the right, while lower ones go to the left. Finally, there's the `build()` method. This just takes all of the parameters you put in, and returns a new `ButtonWidget` with your parameters.
Now, after we make our button, there's this line where we add our button as a drawable child. This makes so our button actually appears and is rendered onto the screen. You don't need to do anything else for this to be rendered.

All of that, is to make 1 `ButtonWidget`. But fear not, this is all mostly just some boilerplate. It's not too complicated, but if you make a lot of them it can quickly become a big mess.

Now for text widgets. This is actually a lot simpler than you think. Here's some example code to make a text widget (which is actually a `TextFieldWidget`):
```java
protected void init() {
	/* ... */
	
	TextFieldWidget exampleTextField = new TextFieldWidget(mc.textRenderer, this.width / 2 - 75, this.height / 2 + 50, 150, 20, Text.of("intfield"));
	this.addDrawableChild(exampleTextField);
```
The constructor for a `TextFieldWidget` takes in: `TextRenderer textRenderer, int x, int y, int width, int height, Text text`. The first parameter is most definitely just `mc.textRenderer` (where `mc` is the variable we defined way up in the config class), and here I'm just centering our text field and adding a bit onto the y value to make it appear below the button we made earlier. I'm unsure of what the use of the `Text` object at the end is, but I usually just leave the value at "intfield". Once again we add the object as a drawable child to make it render. We can access the value in the text field by using `yourTextFieldObjectName.getText()`. Here's an example of just that using a "Done" button that will close our config screen and save the value in the text field:
```java
protected void init() {
	TextFieldWidget textField = new TextFieldWidget(mc.textrenderer, this.width / 2 - 75, this.height / 2, 150, 20, Text.of("intfield"));
	this.addDrawableChild(textField);

	ButtonWidget doneButton = ButtonWidget.builder(Text.of("Done"), button -> {
		mc.setScreen(null); // close the screen
		String contents = textField.getText();

		try {
			int out = Integer.parseInt(contents);
		} catch (NumberFormatException e) {
			mc.player.sendMessage("The input you gave was not an integer!");
			return; // don't update our property with the bad value
		}

		MainClient.tulipInstance.saveProperty("property", out);
	}).dimensions(this.width / 2, (int) (this.height / 1.1), 150, 20).build();
	this.addDrawableChild(doneButton);
}
```
So lets go through this step by step. First, we make a new text field object. We've already done this before. Next, the `doneButton` itself. Here in the on click lambda function, we close the config screen, then grab the contents of the text field, then try to parse it into an int. If this fails, it will throw a `NumberFormatException` which we catch and then send a message to the player saying that the value entered was not an integer. We then return so we don't accidentally update our property with a bad value, and that's it. The rest is stuff I already explained at the top. Later when we need the property, we can access it with `MainClient.tulipInstance.getInteger("property")`.

Now, what if we want to access our config screen? To do this, I usually use a custom command to open the screen, but there's a number of ways to do this like injecting into the options menu class and adding a button in there that opens the screen and many more creative solutions, but here I'll explain how to register a command and make it open our screen. First, head into `MainClient.java`. Then in the `onClientInitialize()` method, write these following lines:
```java
public void onClientInitialize() {
	/* ... */

	ClientCommandRegistrationCallback.EVENT.register(((dispatcher, registryAccess) ->
dispatcher.register(ClientCommandManager.literal("commandname").executes(context -> {
		mc.send() -> mc.setScreen(new ConfigScreen(Text.of("config"))));
		return 1;
	}))));
```

And as much as that seems like a ton of complicated stuff, it really isn't. The only part that matters here is the `executes(context -> {})` part, where that lambda is the code run whenever your command is executed (or run basically). In there, we use yet another lambda to open our screen, and then return 1 for success. And now if we run our command, we will see that our config screen pops up and we're finally done with making a config screen class.
		
And that's about it for making a config screen with Tulip. Thanks for using Tulip as your config API!
If you have any questions or are encountering any errors, make an issues page and I'll be sure to help you out.