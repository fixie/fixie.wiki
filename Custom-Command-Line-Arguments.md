A discovery or execution customization class can access arbitrary command line arguments. Any command line arguments which appear after the special `--` separator argument will be model-bound to your constructor arguments.

For instance, let's say you want to mark some of your tests as being in special categories, such as those which take a long time to run, or those which perform full integration tests with less-than-reliable systems. You'd like these to run only when you explicitly ask for them. First, define a few attributes:

```cs
[AttributeUsage(AttributeTargets.Method, Inherited = false)]
public abstract class Category : Attribute
{
    public string Name => GetType().Name;
}

[AttributeUsage(AttributeTargets.Method, Inherited = false)]
public class LongRunning : Category { }

[AttributeUsage(AttributeTargets.Method, Inherited = false)]
public class Integration : Category { }
```

Next, our testing convention accepts an optional array of category names in its constructor, and uses them to customize the discovery phase: *a method with one of these attributes isn't a test method unless the user asked for it to run*.

```cs
using Fixie;

public class TestingConvention : Discovery
{
    public TestingConvention(string[] include)
    {
        Methods
            .Where(x => MethodShouldRun(x, include));
    }

    static bool MethodShouldRun(MethodInfo method, string[] include)
    {
        var categories = method.GetCustomAttributes<Category>().ToArray();

        if (categories.Length == 0)
            return true;

        return categories.Any(category => include.Contains(category.Name));
    }
}
```

Armed with this testing convention, test methods can be marked with these optional categories:

```cs
public class ExampleTests
{
    [LongRunning]
    public void GetNextChessMove()
    {
        //A long-running test.
    }

    [Integration]
    public void IntegrateWithUnreliableService()
    {
        //An integration test intended for a CI build.
    }

    public void AlwaysRuns()
    {
        //A test that always runs.
    }
}
```

Lastly, we can optionally include categories at the command line:

```
dotnet fixie --configuration Release -- --include LongRunning --include Integration
```

At runtime, the values after `--` are bound to the `TestingConvention` constructor parameters by naming convention and type hints: `new string[] { "LongRunning", "Integration" }`. Most arguments will naturally appear as `--name value` pairs. However, if a constructor argument is a `bool`, then you can avoid an explicit value and simply include the `--name` to signify `true`.