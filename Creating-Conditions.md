It's quite simple, really. All you need is some lines of code inside your `ModInitializer`!

## Creating Custom Conditions

```java
public class MyMod implements ModInitializer {
    @Override
    public void onInitialize() {

    }
}
```

This is a simple mod initializer. If you don't understand what this does,
read [the Fabric Wiki](https://fabricmc.net/wiki/doku.php).

### Creating a Condition Object

In order to register a condition, we have to first create it. here's how:

```java
public class MyMod implements ModInitializer {
    public static final RecipeCondition MY_CONDITION = x -> true;
    // ...
}
```

You may have noticed that we are assigning a *lambda expression* to the `RecipeCondition` type. Yes, it is a functional
interface.

The `RecipeCondition` interface:

```java

@FunctionalInterface
public interface RecipeCondition {
    boolean check(RecipeConditionParameter value);
}
```

A `RecipeCondition` takes in one `RecipeConditionParameter` and returns a `boolean`. An example condition that matches when the parameter
is `"hello"` as a Json string:

```java
value -> value.string().equals("hello");
```

The `RecipeConditionParameter` class (only important methods shown):
```java
public final class RecipeConditionParameter {
    public static RecipeConditionParameter createString(@NotNull String string) {
        return createJsonElement(new JsonPrimitive(string));
    }
    public static RecipeConditionParameter createJsonElement(@NotNull JsonElement json) {
        return new RecipeConditionParameter(json);
    }
    public static RecipeConditionParameter createInt(int i) {
        return createJsonElement(new JsonPrimitive(i));
    }
    @NotNull
    public JsonElement getValue() {
        return value;
    }
    // various shortcuts like string() and bool()
}
```
In short, this class represents a Json element.

There is also `RecipeCondsUtil`, which helps creating conditions. So, using it, `value -> value.string().equals("hello")` becomes
```java
RecipeCondsUtil.stringParam(value -> value.equals("hello"))
```
Yes, it is a bit long, but it works quite well with more complex structures.

### Registering the condition

So, you now have a condition object, nice! Here's how to register it:

```java
public class MyMod implements ModInitializer {
    public static final RecipeCondition MY_CONDITION = // ...

    // ...
    @Override
    public void onInitialize() {
        Registry.register(RecipeConds.RECIPE_CONDITION, new Identifier("modid", "my_condition"), MY_CONDITION);
    }
}
```

(Don't forget to replace `"modid"` with your mod ID, of course.)

### Advanced Conditions
So... You want to accept numbers and objects, don't you? Here's how.

```java
public static final RecipeCondition MY_OBJECT_CONDITION = RecipeCondsUtil.objectParam(object -> {
    if (object.get("hello")...) {
        return true;
    } else return false;
});
```
This uses the utilities class to create a condition that accepts a `JsonObject`. Here we use the object to get the `hello` property and do stuff with it.

You can also look through the other methods inside `RecipeCondsUtil`, and if you don't find what you need you can always create the condition manually.

Here's a condition from the test mod that accepts an array and logs it:
```java
RecipeCondsUtil.arrayParam(arr -> {
    logger.info(arr.toString());
    return true;
}
```

If you pass a parameter that its type isn't what the condition expects, a `RuntimeException` (Wrapped around by a `JsonParseException`) will be thrown.

## Examples
You can see the Built-in Conditions [here](https://github.com/YTG1234/fabric-recipe-conditions/blob/main/src/main/java/io/github/ytg1234/recipeconditions/impl/registry/RecipeConditions.java).
