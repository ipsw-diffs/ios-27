## newfs_apfs

> `/System/Library/Filesystems/apfs.fs/newfs_apfs`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x51e5c
+3288.80.7.0.0
+  __TEXT.__text: 0x51eac
   __TEXT.__auth_stubs: 0x8e0
-  __TEXT.__cstring: 0xfaa4
+  __TEXT.__cstring: 0xfab1
   __TEXT.__const: 0x8480
   __TEXT.__unwind_info: 0x870
   __DATA_CONST.__const: 0x570

   - /usr/lib/libutil.dylib
   Functions: 720
   Symbols:   157
-  CStrings:  1322
+  CStrings:  1323
 
Functions:
~ sub_10001bed8 : 900 -> 920
~ sub_1000242a8 -> sub_1000242bc : 1584 -> 1600
~ sub_100026958 -> sub_10002697c : 2696 -> 2712
~ sub_1000273e0 -> sub_100027414 : 40 -> 68
CStrings:
+ "3288.80.7"
+ "btree_level_count"
- "3288.60.11.0.1"
```
