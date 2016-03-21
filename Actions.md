Actions are performed per selected baseline.

You can define multiple actions per filter.

## CLI commands

### cmd

`cmd(String command)`

```groovy
actions {
    cmd 'echo Today is a good day.'
}
```

`cmd(String command, String path)`

```groovy
actions {
    cmd 'echo Today is a good day. >> output.log', 'd:/migration/logging'
}
```

## Git commands

### git

`git (String command)`

```groovy
actions {
    git 'commit -m$name'
}
```

## Custom actions

### custom

`custom(Closure closure)`

```groovy
actions {
    custom { map ->
        // custom trace messages
	    def timestamp = new Date().toTimestamp()
	    println "Started migrating $map.baselineName at $timestamp"
	}
}
```
*Note: The parameter passed in is the extraction HashMap<String, Object> created by the extractions.*