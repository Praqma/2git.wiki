## Hello, cc2git!

This basic script will make commits for all the baselines made since 2015 started.

```groovy
migrate {
    // The component/stream to get our baselines from
    component('_Client@\\2Cool') {
        stream('Client_Int@\\2Cool') {
            migrationSteps {
                filter {
                    // The criteria for selecting our baselines
                    criteria {
                        afterDate 'dd-MM-yyy', '01-01-2015'
                    }
                    // The values to register for use in our actions
                    extractions {
                        baselineProperty([myBaselineName: 'shortname'])
                    }
                    // The actions to register for the selected baselines
                    actions {
                        git 'add .'
                        git 'commit -m "$myBaselineName"'
                    }
                }
            }
        }
    }
}
```

## Cookie cutter migration

A simple migration script showing off what can be done.

```groovy
def componentName = '_Client@\\2Cool_PVOB' 
def streamName = 'Client_migr@\\2Cool_PVOB'
def startDate = '31-05-2015'
def gitDir = "e:/cc2git/$componentName/.git"
def gitWorkTree = "e:/cc2git/$componentName/tree"
def clearCaseView = "e:/cc2git/$componentName/view"

migrate{
    component(componentName) {
        migrationOptions {
            git {
                dir gitDir
                workTree gitWorkTree
                ignore 'build.log', 'test.log'
                user 'praqma'
                email 'support@praqma.net'
            }
            clearCase {
                components 'all'
                readOnlyMigrationStream true
                migrationProject 'migration'
                view clearCaseView
                flattenView 1
            }
        }
        stream(streamName) {
            branch 'master'
            migrationSteps {
                filter {
                    criteria {
                        afterDate 'dd-MM-yyy', startDate
                        promotionLevels 'INITIAL'
                    }
                    extractions {
                        baselineProperty([name: 'shortname'])
                    }
                    actions {
                        git 'add .'
                        git 'commit -m"$name"'
                    }                    
                    filter {
                        criteria {
                            promotionLevels 'TESTED', 'RELEASED'
                        }
                        extractions {
                            baselineProperty([level: 'promotionLevel'])
                        }
                        actions {
                            git 'tag $level-$name'
                        }
                    }
                }
            }
        }
    }
}
```