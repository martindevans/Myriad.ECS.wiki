A collect query collects matched entities into a collection, using a "collector".

For example, to collect into a `Dictionary`:

```csharp
// Define an "IQueryCollector" which puts things into a dictionary
public readonly struct DictionaryCollector<TC>(Dictionary<Entity, TC> Dict)
    : IQueryCollector<TC>
    where TC : IComponent
{
    public void Add(Entity e, ref TC tc) => Dict[e] = tc;
    public void AddCapacity(int capacity) => Dict.EnsureCapacity(Dict.Count + capacity);
}

// Define what's being matched
var filter = new QueryDescription().Include<TComponent>().Exclude<SomethingElse>().Build(world);

// Execute query
var output = new Dictionary<Entity, TComponent>();
return world.Collect<DictionaryCollector<TComponent>, TComponent>(new(output), filter);
```

Myriad provides an implementations for lists. Either just collecting the entity, or collecting a tuple of all components.