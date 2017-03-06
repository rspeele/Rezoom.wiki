# Plugins

We should let users extend Rezoom.SQL with their own plugins, which
could implement custom [linters](Linters.md) and backends.

The idea here is that you can point to your own .dlls in rzsql.json like so:

```
{    ...
     plugins: ["MyBackend.dll", "../packages/3rdParty/3rdPartyLinter.dll"],
     ...
}
```

These paths should be resolved relative to the directory of
rzsql.json. Any classes with public parameterless constructors in the
given assemblies, which implement either `ILinter` or `IBackend`
should be instantiated and added to the list of possible linters and
backends.

The current parser implementation should be changed (Config.fs) so the
backend can be any string. It'll be looked up after the config is
parsed, so it can be resolved against the loaded assemblies.