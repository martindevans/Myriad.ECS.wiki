A SIMD query is a type of [ChunkQuery](ChunkQuery) which returns data re-interpreted as a SIMD vector. This is rarely useful, but it is _extremely_ fast when it fits the problem.

A vector query is defined as a type, which takes type parameters indicating what the component will be re-interpreted as. For example, here the component will be re-interpreted as a `float` and will be passed as a SIMD `Vector<float>`:

```csharp
private struct AddFloats
    : IVectorChunkQuery1<float, float>
{
    public readonly void Execute(Span<Vector<int>> t0, Span<Vector<float>> t0, int offset, int padding)
    {
        for (var i = 0; i < t0.Length; i++)
            t0[i] += t0[i];
    }
}
```

It is not always possible to fit all the data perfectly into a set of vectors, for example:

 - Component contains `Vector3`
 - re-interpret as `float`
 - There are 7 components, i.e. 21 floats
 - SIMD vector contains 8 floats

In this case you can fill 2 vectors completely (16 floats) and there will be 5 left over. This is where the `offset` and `padding` parameters are used. The final call to `Execute` will pass a vector that has the final data, possibly with some padding. `offset` indicates how far "through" a single component the first parameter is. In the above example it would be 1.