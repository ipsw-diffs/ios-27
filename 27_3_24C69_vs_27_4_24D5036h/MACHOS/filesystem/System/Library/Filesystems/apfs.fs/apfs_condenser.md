## apfs_condenser

> `/System/Library/Filesystems/apfs.fs/apfs_condenser`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x4d35c
+3288.80.7.0.0
+  __TEXT.__text: 0x4d3ac
   __TEXT.__auth_stubs: 0x780
-  __TEXT.__cstring: 0xf81b
+  __TEXT.__cstring: 0xf828
   __TEXT.__const: 0x220
   __TEXT.__unwind_info: 0x850
   __DATA_CONST.__const: 0x8f8

   - /usr/lib/libutil.dylib
   Functions: 685
   Symbols:   134
-  CStrings:  1267
+  CStrings:  1268
 
Functions:
~ sub_100020534 : 900 -> 920
~ sub_100028904 -> sub_100028918 : 1584 -> 1600
~ sub_10002afb4 -> sub_10002afd8 : 2696 -> 2712
~ sub_10002ba3c -> sub_10002ba70 : 40 -> 68
CStrings:
+ "3288.80.7"
+ "btree_level_count"
- "3288.60.11.0.1"
```
