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
