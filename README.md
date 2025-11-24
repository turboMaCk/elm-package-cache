# Elm Package Cache

Shell cript utilities to transfer elm package cache from one computer to another.
Like from your laptop to CI when package.elm-lang.org is down.

## pacakges.elm-lang.org is down! How can I fix my CI builds?

create an archive from your existing (and working) local package cache

```bash
$ ./create-cache
```

This will create `elm-home.tar.gz`.

Either **commit** or in other way transfer this file to your CI.

in CI add step that:

```
$ ./restore-cache
```

