Myriad supports "Phantom Components", these are defined by `IPhantomComponent` instead of `IComponent`.

```csharp
public interface IPhantomComponent : IComponent;
```

When an Entity with any phantom components is destroyed the entity is not actually destroyed, instead it becomes a "phantom". Phantom entities are automatically **excluded** from queries and must be explicitly included with `.Include<Phantom>`.

A phantom entity can be destroyed in two ways:
 - Explicitly delete it again.
 - Remove all components which implement `IPhantomComponent`.

Phantom components can be used as an "event" when an entity is created or destroyed. A common pattern in a stateful system is this:

1. Define a `Phantom Component` which is private to a system called `Bound`.
2. Find entities which **do** have a set of components you're interested in but **do not** have `Bound`. All entities matched by this query are new, run one-time setup for them.
3. Find entities which **do** have a set of components you're interested in and **do** have `Bound`. These are entities which you've previously found, do whatever per-frame work is needed.
4. Find entities which **do** have `Bound` and also **do** have `Phantom`. These entities are dead, do whatever cleanup is necessary and then remove `Bound`.

Once all systems have removed their binding components the entity will have no more phantom components and will finally disappear.