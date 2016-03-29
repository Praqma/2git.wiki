## Script arguments

Both positional or named arguments can be passed into the script.
Positional arguments are accessible through the 'args' variable while the named arguments will be available as regular variables.

`groovy Run.groovy myDslScript.groovy myArgument`
```groovy
println args[1] // myArgument
```

`groovy Run.groovy myDslScript.groovy foo="bar and baz"`
```groovy
println foo     // bar and baz
```

## Output read-only/modifiable component baselines

Call logDependencies from the script root to output read-only/modifiable foundation baselines to a log file.
This is mostly used for helping you manage dependencies during your migration.

`logDependencies(String fullyQualifiedStreamName, String logFileName)`

```groovy
logDependencies('stream:myStream@\\myVob', 'e:/cc2git/log/dependencies.txt')
```

## Changing the default branch name

By default, commits are migrated to a branch which shares the name of the stream you're migrating from.
You can define a custom branch name in the stream context.

`branch(String name)`

```groovy
stream('foo@\bar') {
    branch 'master'
    migrationSteps {
        // ...
    }
}
```

## Code execution before/after migrations

There's a number of ways to go about executing code before or after migrations.
You can either simply put code before or after migrate blocks, or make use of the `before` and `after` closures in the migrate block.

```groovy
println "Before!"
migrate {
    //...
}
println "After!"
```
```groovy
migrate {
    before {
        println "Before!"
    }
    after {
        println "After!"
    }
}
```