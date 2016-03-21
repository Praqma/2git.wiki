## Hello, cc2git!

```groovy
migrate {
    // The component/stream to get our baselines from
    component('_Client@\\2Cool') {
        stream('Client_Int@\\2Cool') {
            migrationSteps {
                filter {
                    // The criteria for selecting our baselines
                    criteria {
                        afterDate 'dd-MM-yyy', '01-01-2015'    // since 2015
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