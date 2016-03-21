Extractions are used to build up a key/value map which can be used during the actions.
Here you can extract information from your baseline, file system, web API etc.

You can define multiple extractions per filter.

## Baseline properties

### baselineProperty

`baselineProperty (Map<String, String> mappingValues)`

```groovy
extractions {
    /* Map the 'shortname' property to the 'name' variable for use in the actions. */
    baselineProperty [name: 'shortname', level: 'promotionLevel']
}
```
*Note: Runs in the context of a [COOL Baseline](https://github.com/Praqma/cool/blob/master/src/main/java/net/praqma/clearcase/ucm/entities/Baseline.java).*

## Custom extractions

### custom

`custom (Closure<HashMap<String, Object>> closure)`

```groovy
extractions {
    // build a custom HashMap
    custom { baseline ->
        // read some data from a file in the view
        String projectVersion = new File("$workTree/foo/model/version.txt").text
        return [version: projectVersion, name: baseline.shortname]
    }
}
```
*Note: The parameter passed in is a [COOL Baseline](https://github.com/Praqma/cool/blob/master/src/main/java/net/praqma/clearcase/ucm/entities/Baseline.java).*
