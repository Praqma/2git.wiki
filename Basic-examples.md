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