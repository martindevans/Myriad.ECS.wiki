A chunk query is the same as a `[Query](Query)` and has all the same overloads. However, instead of executing code one entity at a time, entire chunks are passed together. This can be faster when dealing with very large numbers of entities.

```csharp
public struct ExampleQueryType
    : IChunkQuery2<Component1, Component2>
{
    public void Execute(ReadOnlySpan<Entity> e, Span<Component1> c1, Span<Component2> c2) { /* whateever */ }
}

void DoQuery()
{
    world.ExecuteChunk<ExampleQueryType, Component1, Component2>();
}
```

## Parallelism

There is a parallel mode of chunk queries available, which will execute all chunks in parallel.

```csharp
void DoParallelQuery()
{
    world.ExecuteChunkParallel<ExampleQueryType, Component1, Component2>();
}
```