Migration options can be defined per component block.

Git options are defined in a nested 'git' block.

```
migrate{
    component("foo") {
        migrationOptions {
            git {
                // Options go here!
            }
        }
    }
}
```

## Output directories

### dir

Used to specify the git repository's path. Defaults to `./output/.git`.

`dir(String path)`
```
migrationOptions {
    git {
        dir '/home/me/migration/.git'
    }
}
```

### workTree

Used to specify the git work tree's path. Defaults to `./output/tree`.

`workTree(String path)`
```
migrationOptions {
    git {
        workTree '/home/me/migration/tree'
    }
}
```
## .gitignore

### ignore

Allows you to add lines to the .gitignore file.
The following values are always added by default: `'*.updt', 'lost+found', 'view.dat'`

`ignore(String.. entry)`
```
migrationOptions {
    git {
        ignore '*.log', '*.tmp'
    }
}
```

## User configuration

### user

Used to configure the git user name.

`user(String name)`
```
migrationOptions {
    git {
        user 'averagejoe'
    }
}
```

### mail

Used to configure the git user mail.

`mail(String adress)`
```
migrationOptions {
    git {
        mail 'joe@average.biz'
    }
}
```