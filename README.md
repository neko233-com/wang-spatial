# wang-spatial

English | [简体中文](README-CN.md)

2D spatial primitives: AABB, circles and ray-AABB intersection.

## APIs

- `Aabb` constructors, containment, overlap and merge
- `Circle` containment/intersection helpers
- `RayAabb` hits with entry distance and normal

## Test

```bash
CWANG=0 wang test tests/*.test.wang
CWANG=0 wang test --native tests/*.test.wang
```
