## Portrait

> `/System/Library/PrivateFrameworks/Portrait.framework/Portrait`

```diff

-560.60.5.0.0
-  __TEXT.__text: 0x94110
+560.80.4.0.0
+  __TEXT.__text: 0x9410c
   __TEXT.__delay_helper: 0x264
   __TEXT.__objc_methlist: 0x9af4
   __TEXT.__const: 0x20b00
Symbols:
+ -[PTEffectPersonSegmentation initWithMetalContext:colorSize:prewarmOnly:asyncInitQueue:sharedResources:]
+ _OBJC_IVAR_$_PTEffectPersonSegmentation._msrColorResize
- -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:prewarmOnly:asyncInitQueue:sharedResources:]
- _OBJC_IVAR_$_PTEffectPersonSegmentation._msrColorPyramid
Functions:
~ -[PTRaytracingV5001 initWithMetalContext:colorSize:tileSize:tileExtend:disparitySize:debugRendering:verbose:options:quality:] : 3360 -> 3368
~ -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:prewarmOnly:asyncInitQueue:sharedResources:] -> -[PTEffectPersonSegmentation initWithMetalContext:colorSize:prewarmOnly:asyncInitQueue:sharedResources:] : 1088 -> 1080
~ ___122-[PTEffectRenderer initWithDescriptor:metalContext:depthPrioritization:humanDetections:prevTemporalState:sharedResources:]_block_invoke : 236 -> 224
~ -[PTRaytracingV6001 initWithMetalContext:colorSize:tileSize:tileExtend:disparitySize:debugRendering:verbose:options:quality:] : 3360 -> 3368
```
