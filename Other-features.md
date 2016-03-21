## Script arguments

Both positional or named arguments can be passed into the script.

`groovy Run.groovy myDslScript.groovy myArgument`
```groovy
println args[1] // myArgument
```

`groovy Run.groovy myDslScript.groovy foo="bar and baz"`
```groovy
println foo     // bar and baz
```

## Output read-only/modifiable component baselines

Call from script root to output read-only/modifiable component baselines to a logfile.
Useful for managing dependencies during your migration.

`logDependencies(String fullyQualifiedStreamName, String logFileName)`

```groovy
logDependencies('stream:myStream@\\myVob', 'e:/cc2git/log/dependencies.txt')
```

## Picking branch names

By default, the branch name commits are migrated to is that of the stream you're migrating from.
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