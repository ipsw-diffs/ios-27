## sm_stats

> `/System/Library/Filesystems/apfs.fs/sm_stats`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x44560
+3288.80.7.0.0
+  __TEXT.__text: 0x445b0
   __TEXT.__auth_stubs: 0x730
-  __TEXT.__cstring: 0xce98
+  __TEXT.__cstring: 0xceaa
   __TEXT.__const: 0x1c8
   __TEXT.__unwind_info: 0x730
   __DATA_CONST.__const: 0x6f8

   - /usr/lib/libutil.dylib
   Functions: 597
   Symbols:   130
-  CStrings:  1055
+  CStrings:  1056
 
Functions:
~ sub_1000144f0 : 900 -> 920
~ sub_10001c598 -> sub_10001c5ac : 1584 -> 1600
~ sub_10001e250 -> sub_10001e274 : 2696 -> 2712
~ sub_10001ecd8 -> sub_10001ed0c : 40 -> 68
CStrings:
+ "btree_level_count"
```
