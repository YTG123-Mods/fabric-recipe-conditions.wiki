It's quite simple, really. All you need is some lines of code inside your `ModInitializer`!

## Creating Custom Conditions
```java
public class MyMod implements ModInitializer {
    @Override
    public void onInitialize() {

    }
}
```
This is a simple mod initializer. If you don't understand what this does, read [the Fabric Wiki](https://fabricmc.net/wiki/doku.php).

### Creating a Condition Object
In order to register a condition, we have to first create it. here's how:
```java
public class MyMod implements ModInitializer {
    public static final RecipeCondition MY_CONDITION = x -> true;
    // ...
}
```

You may have noticed that we are assigning a *lambda expression* to the `RecipeCondition` type. Yes, it is a functional interface.

The `RecipeCondition` interface:
```java
@FunctionalInterface
public interface RecipeCondition {
    boolean check(String value);
}
```

A `RecipeCondition` takes in one `String` and returns a `boolean`. An example condition that matches when the parameter is `"hello"`:
```java
value -> value.equals("hello");
```

### Registering the condition
So, you now have a condition object, nice! Here's how to register it:
```java
public class MyMod implements ModInitializer {
    public static final RecipeCondition MY_CONDITION = // ...
    // ...
    @Override
    public void onInitialize() {
        Registry.register(
            RecipeConditionsRegistries.RECIPE_CONDITION,
            new Identifier("modid", "my_condition"),
            MY_CONDITION
        );
    }
}
```
(Don't forget to replace `"modid"` with your mod ID, of course.)

If you want to register a lot of conditions, it can get pretty long typing out this monstrosity of a method call each time, so you can make a helper method:
```java
public class MyMod implements ModInitializer {
    // ...
    private static void registerCondition(Identifier id, RecipeCondition condition) {
        Registry.register(RecipeConditionRegistries.RECIPE_CONDITION, id, condition);
    }
}
```
Now you can call this method instead of calling `Registry.register`.

And yeah, that's all there is to it!
## Examples
You can see the Built-in Conditions [here](https://github.com/YTG1234/fabric-recipe-conditions/blob/main/src/main/java/io/github/ytg1234/recipeconditions/registry/RecipeConditions.java).
