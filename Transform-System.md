Myriad includes an optional system for updating hierarchical transforms.

## System Setup

Create a new system derived from `BaseUpdateTransformHierarchySystem<TData, TTransform, TLocalTransform, TWorldTransform, TTransformParent>`.

- `TData`: The normal system data parameter.
- `TTransform : ITransform`: The types of the transform (e.g. a matrix).
- `TLocalTransform : ILocalTransform`: A component which represents the local transform of an entity, relative to it's parent.
- `TWorldTransform : IWorldTransform`: A component which represents the world transform of an entity. Automatically calculated by this system.
- `TTransformParent : ITransformParent`: A component which specifies the parent of an entity in the transform hierarchy.
  - `Myriad.ECS.Components.TransformParent` component is provided as a ready made implementation.

Optionally, you may override the `LoopDetected(Entity entity)` method. If a loop of parent is detected this method will be called with an arbitrary entity in the loop.

## ITransform

Transforms are represented by `ITransform`. This interface has a `Compose` method, which composes together a parent and child transform:

```csharp
struct OffsetTransform
    : ITransform<OffsetTransform>
{
    public Vector3 Offset;

    OffsetTransform Compose(OffsetTransform child)
    {
        return new()
        {
            Offset = Offset + child.Offset;
        };
    }
}
```