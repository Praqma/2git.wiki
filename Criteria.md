Criteria are used by filters to select sets of baselines.

You can define multiple criteria per filter.

## Baseline creation date

### afterBaseline

`afterBaseline (String baselineName)`

```groovy
criteria {
    afterBaseline 'v1.0.0\\@myVob'
}
```

### afterDate

`afterDate (Date date)`

```groovy
criteria {
    afterDate (new Date() - 100) // 100 days ago
}
```

`afterDate (String format, String date)`

```groovy
criteria {
    afterDate 'dd-MM-yyyy', '20-06-2010'
}
```

## Baseline name

### baselineName

`baselineName (String regex)`

```groovy
criteria {
    baselineName(/v(\d+\.?){3}/) //ex.: v1.0.12
}
```

## Promotion level

### promotionLevels

`promotionLevels (String... promotionLevels)`

```groovy
criteria {
    promotionLevels 'TESTED', 'RELEASED'
}
```

## Custom criteria

### custom

`custom (Closure<Boolean> closure)`

```groovy
criteria {
    custom { baseline ->
        println "Testing baseline name length."
		return baseline.shortname.length() <= 10
    }
}
```
*Note: The parameter passed in is a [COOL Baseline](https://github.com/Praqma/cool/blob/master/src/main/java/net/praqma/clearcase/ucm/entities/Baseline.java).*
