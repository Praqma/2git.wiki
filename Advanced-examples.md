## Continuous migration

Commit baselines from where you last left off.
Useful when keeping both VCS's alive during a bigger migration project.

```groovy
migrate{
    component('foo@\\bar') {
        migrationOptions {
            git {
                dir '/home/me/migration/.git'
                workTree '/home/me/migration/tree'
            }
        }
        stream('baz@\\bar') {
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

## Git promotion levels

Tag all baselines with their promotion level.

```groovy
migrate{
    component('foo@\\bar') {
        stream('baz@\\bar') {
            migrationSteps {
                filter {
                    criteria {
                        afterDate 'dd-MM-yyy', '01-01-2016'
                    }
                    extractions {
                        baselineProperty([name: 'shortname', level: 'plevel'])
                    }
                    actions {
                        git 'add .'
                        git 'commit -m"$name"'
                        git 'tag "$level-$name"'
                    }
                }
            }
        }
    }
}
```

It's then easy to define a git alias to help you list commits per promotion level.
A simplistic way of doing this is creating a simple alias for `git tag`

e.g.:
```
[alias]
    lt = !git tag -l "$1*"
```
`git lt RELEASED`