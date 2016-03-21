## cc2git components

### Run

Run (_src/main/groovy/Run.groovy_) is the entry point to a cc2git migration.
It is the engine that interprets and executes your migration scripts.
Get this off the GitHub repository.

### Migration script

Your migration script is Groovy script containing cc2git DSL methods.
This is where you'll define what and how you want to migrate your ClearCase components.
Take a look at some wiki examples for inspiration.

## Running the DSL

Execute `Run.groovy` and supply your cc2git dsl script as its first parameter.

ex.: `groovy run myScript.groovy`
