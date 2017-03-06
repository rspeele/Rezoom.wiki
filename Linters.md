# Linters

There oughta be an extra step between typechecking and converting to
raw SQL for the chosen backend. This extra step should check queries
for things that are valid, but almost definitely undesirable.

The first such linter should be an "expression is always true/false"
linter. The main case where this must work is for comparisons of the
form "expr = null" or "expr <> null", which are both always false, and
are easy to accidentally write when you forget SQL nulls are insane.

Ideally the way this would work is by using reflection to check all
the loaded DLLs for implementations of an `ILinter` interface, which
would be something like:

```fsharp
type ILinter =
    abstract member LinterName : Name
    abstract member Lint : TTotalStmt -> unit
```

Or perhaps:

```fsharp
type ILinter =
    abstract member LinterName : Name
    abstract member Lint : TTotalStmt : (SourceInfo * string) seq
```

The latter would be more annoying to program linters for, but could
give multiple errors at a time. Maybe that would be good, but simpler
is probably better.

Either way, the linters in use would be controlled by an option in
rzsql.json, like so:

```
{    ...
     linters: ["ConstantExpression", "PossibleDivisionByZero"],
     ...
}
```

This would be one of the potential applications for
[plugins](Plugins.md).