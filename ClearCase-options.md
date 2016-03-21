Migration options can be defined per component block.

ClearCase options are defined in a nested 'clearCase' block.

```
migrate{
    component("foo") {
        migrationOptions {
            clearCase {
                // Options go here!
            }
        }
    }
}
```

## Output directory

### view
Used to specify the clearCase view's path. Defaults to `./output/view`.

`view(String path)`
```
migrationOptions {
    clearCase {
        view '/home/me/migration/myView'
    }
}
```

## Load rules

### components

Allows you to specify either to load `ALL` or only `MODIFIABLE` components. Defaults to `MODIFIABLE`.

`components(String tag)`
```
migrationOptions {
    clearCase {
        components 'ALL'
    }
}
```

## Temporary stream/view options

### readOnlyMigrationStream

Allows you to create the temporary migration stream as a read-only stream.
Speeds up the migration, but currently breaks only loading `MODIFIABLE` components.

`readOnlyMigrationStream(boolean readonly)`
```
migrationOptions {
    clearCase {
        readOnlyMigrationStream true
    }
}
```

### migrationProject

Setting this will create the temporary stream as a child stream to the given project's integration stream.
By default, the temporary stream will be created as a child stream of the one you're migrating.

`migrationProject(String projectName)`
```
migrationOptions {
    clearCase {
        migrationProject 'Migration'
    }
}
```

## View manipulation

### flattenView

Used for 'flattening' the folder structure after copying the view's contents to the Git repository.
Subdirectories of the root are emptied into the root and deleted.

`flattenView(Integer amountOfSquashes)`
```
migrationOptions {
    clearCase {
        flattenView 1
    }
}
```

