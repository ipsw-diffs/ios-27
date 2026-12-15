## dyld

> `/usr/lib/dyld`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__AUTH_CONST.__const`
- `__DATA.__data`
- `__DATA_DIRTY.__all_image_info`
- `__DATA_DIRTY.__data`

```diff

-27200.1.0.0.0
-  __TEXT.__text: 0x9f360
-  __TEXT.__const: 0x19c8
-  __TEXT.__cstring: 0x126a2
-  __TEXT.__unwind_info: 0x35d0
+27300.0.0.0.0
+  __TEXT.__text: 0x9f584
+  __TEXT.__const: 0x19e8
+  __TEXT.__cstring: 0x126b7
+  __TEXT.__unwind_info: 0x35d8
   __DATA_CONST.__const: 0x5668
   __AUTH_CONST.__const: 0x2760
   __DATA.__data: 0x1c0

   __DATA_DIRTY.__bss: 0x1bc0
   __TPRO_CONST.__data: 0xe1
   __TPRO_CONST.__allocator: 0x20000
-  Functions: 3430
-  Symbols:   3277
+  Functions: 3432
+  Symbols:   3278
   CStrings:  2262
 
Symbols:
+ __Z6sha256NSt3__14spanIKhLm18446744073709551615EEES2_NS0_IhLm32EEE
+ __ZNK5dyld412RuntimeState19fileAlreadyHasTokenEPKcNSt3__14spanIhLm18446744073709551615EEE
- __ZNK5dyld412RuntimeState23fileAlreadyHasBootTokenEPKcRKN5dyld35ArrayIhEE
CStrings:
+ "27300"
+ "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Fri Dec  4 19:15:14 PST 2026; root:libignition-64~30901/libignition_core/RELEASE_ARM64E"
+ "Darwin Ignition Sequence Version 1.0.0: Fri Dec  4 19:15:14 PST 2026; root:libignition-64~30901/libignition_core/RELEASE_ARM64E"
+ "existing PrebuiltLoaderSet file not used because size, content hash, or boot-token differs\n"
+ "updating file attribute on existing PrebuiltLoaderSet file '%s'\n"
- "27200.1"
- "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Sat Nov 14 16:16:52 PST 2026; root:libignition-64~30659/libignition_core/RELEASE_ARM64E"
- "Darwin Ignition Sequence Version 1.0.0: Sat Nov 14 16:16:52 PST 2026; root:libignition-64~30659/libignition_core/RELEASE_ARM64E"
- "existing PrebuiltLoaderSet file not used because boot-token differs\n"
- "updating boot attribute on existing PrebuiltLoaderSet file '%s'\n"
```
