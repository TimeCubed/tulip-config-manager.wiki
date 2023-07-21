# Saving and loading

## save()
Takes no parameters. Saves all of the internal properties to the config file.
Handles file exceptions automatically for the user.

## load()
Takes no parameters. Loads into the internal properties from the config file.
Handles file exceptions automatically for the user. Added bonus: will automatically
save after loading to ensure any new properties will get synced (e.g. if your mod
updated and added some new variables, the properties file will get synced to match
this).

## saveUnsafe()
Takes no parameters. Similar to the `save()` method, but leaves all of the
exception handling up to the user. Useful if you need to run custom code
upon save failure.

## loadUnsafe()
Takes no parameters. Similar to the `load()` method, but leaves all of the
exception handling up to the user. Useful if you need to run custom code
upon load failure. Won't automatically save after loading to sync up new
properties.

# Getting and saving properties

## saveProperty(String key, Object value)
Takes two parameters, a key and a value. The value can be any type, so long as
it is not a custom value (e.g. a class reference or type). Saves the value to
the internal properties variable with the key as an identifier to grab values
from later.

## getInteger(String key) returns int
Takes one parameter which is a key. Grabs the value from the internal properties
variable and parses it into an int, and then returns it. Make sure the key you're
grabbing the value from is an int value, otherwise this may cause problems with
bad values being returned.

## getLong(String key) returns long
Similar to `getInteger()`, but returns a long value instead.

## getFloat(String key) returns float
Similar to `getInteger()`, but returns a float instead.

## getDouble(String key) returns double
Similar to `getFloat()`, but returns a double instead.

## getBoolean(String key) returns boolean
Similar to `getInteger()`, but returns a boolean instead.

## getString(String key) returns String
Similar to `getInteger()`, but returns a String value instead.