Steps:

run `yarn` to install packages
```
    ls -l node_modules/.bin/tsc*
lrwxr-xr-x  1 user  staff  26 Jul  9 13:27 node_modules/.bin/tsc -> ../@typescript/old/bin/tsc
lrwxr-xr-x  1 user  staff  22 Jul  9 13:27 node_modules/.bin/tsc6 -> ../typescript/bin/tsc6
```

Note that `tsc` is linked to `../@typescript/old/bin/tsc`, which is typescript v6.

Expected to see `tsc` linked to `../@typescript/native/bin/tsc`
