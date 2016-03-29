## Continuous migration

The following setup allows you to migrate baselines starting from where you last left off.
This is useful when you plan on keeping both VCS's alive during a bigger migration project.

We do this by adding the baseline selector as a note to the git commit.
Whenever a migration starts, we grab that selector and only migrate baselines that are newer than that baseline.
Note that this approach assumes a read-only git repository.

```groovy
def gitRepo = 'home/me/migration/.git'
def gitTree = 'home/me/migration/tree'

migrate{
    component('comp@\\vob') {
        migrationOptions {
            dir gitRepo
            workTree gitTree
        }
        stream('stream@\\vob') {
            migrationSteps {
                filter {
                    criteria {
                        def lastBaselineName = "git --git-dir $gitRepo notes show HEAD".execute().text
                        if(lastBaselineName){
                            println "Picking up migration from $lastBaselineName."
                            afterBaseline lastBaselineName
                        } else {
                            println "No previous baseline found."
                            afterDate 'dd-MM-yyy', '15-03-2015'
                        }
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