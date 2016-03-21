## Continuous migration

```groovy

migrate{
    component('foo@\bar') {
        migrationOptions {
            git {
                dir '/home/me/migration/.git'
                workTree '/home/me/migration/tree'
            }
        }
        stream('baz@\bar') {
            migrationSteps {
                filter {
                    criteria {
                        promotionLevels 'RELEASED'
                    }
                    extractions {
                        baselineProperty([name: 'shortname', fqname: 'fqname'])
                    }
                    actions {
                        git 'add .'
                        git 'commit -m"$name"'
                        git 'notes add -m"$fqname" HEAD' 
                    }
                }
            }
        }
    }
}
```

In the above example we add the fully qualified baseline name as a note to the commit.
After an initial migration, we can pick up the migration from where it last left off with a new criteria:

```groovy
criteria {
    def lastBaselineName = "git --git-dir $gitWorkTree notes show HEAD".execute().text
    afterBaseline lastBaselineName
    promotionLevels 'TESTED', 'RELEASED'
}
```