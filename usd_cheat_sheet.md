# USD Cheat Sheet

A compact reference for working with **Pixar Universal Scene Description
(USD)**.

## 1. Core File Types

  Format      Purpose
  ----------- ---------------------
  **.usd**    Binary USD file
  **.usda**   ASCII/USD-text
  **.usdz**   Zip-packaged bundle
  **.usdc**   Binary Crate format

## 2. Prims

``` usd
def Xform "Root" {
    def Mesh "Character"
    def Camera "Cam"
}
```

## 3. Attributes & Properties

``` usd
def Mesh "Geo" {
    float3 xformOp:translate = (0, 0, 0)
    double3 points = [ (0,0,0), (1,0,0) ]
}
```

## 4. Composition Arcs

### Sublayer

``` usd
subLayers = [
    @assets/layout.usd@,
    @assets/lighting.usd@
]
```

### Reference

``` usd
def Xform "CharA" (
    references = @characters/hero.usd@
)
```

### Payload

``` usd
def Xform "Tree" (
    payload = @env/tree.usd@
)
```

### Variant Sets

``` usd
def Xform "Prop" {
    variantSets = "model"
    variants "model" = {
        "low"   { payload = @prop_low.usd@ }
        "high"  { payload = @prop_high.usd@ }
    }
}
```

## 5. Layers & Strength

Strongest → weakest: 1. Value Clips 2. Session Layers 3. Sublayers 4.
Defaults in referenced files

## 6. Namespaces

  Operator        Meaning
  --------------- ---------------
  `/World/Char`   Absolute path
  `./Mesh`        Relative
  `../Rig`        Parent

## 7. Python Basics (pxr)

### Load Stage

``` python
from pxr import Usd
stage = Usd.Stage.Open("scene.usd")
```

### Create Prims

``` python
from pxr import UsdGeom
mesh = UsdGeom.Mesh.Define(stage, "/World/Geo")
```

### Read/Write Attrs

``` python
attr = mesh.GetPointsAttr()
attr.Set([(0,0,0),(1,0,0)])
```

## 8. Transforms

``` python
world = UsdGeom.Xformable(prim).ComputeLocalToWorldTransform()
```

## 9. Animation

``` python
attr.Set((0,0,0), time=1)
attr.Set((5,0,0), time=24)
```

## 10. Materials

``` python
from pxr import UsdShade
mat = UsdShade.Material.Define(stage, "/World/Mat")
```

## 11. Usdz Creation

``` bash
usdzip bundle.usdz scene.usd textures/*.png
```

## 12. Tools

  Tool        Usage
  ----------- ---------------
  usdcat      Print/convert
  usdview     Inspect/debug
  usdzip      Package
  usdrecord   Render
