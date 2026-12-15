## apfs_checkseal

> `/System/Library/Filesystems/apfs.fs/apfs_checkseal`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x501a0
+3288.80.7.0.0
+  __TEXT.__text: 0x501f0
   __TEXT.__auth_stubs: 0x760
   __TEXT.__const: 0x4c0
-  __TEXT.__cstring: 0x10169
+  __TEXT.__cstring: 0x1017b
   __TEXT.__unwind_info: 0x920
   __DATA_CONST.__const: 0x7b8
   __DATA_CONST.__cfstring: 0x160

   - /usr/lib/libutil.dylib
   Functions: 751
   Symbols:   133
-  CStrings:  1296
+  CStrings:  1297
 
Functions:
~ sub_10000a7f0 : 900 -> 920
~ sub_100012bc0 -> sub_100012bd4 : 1584 -> 1600
~ sub_100015270 -> sub_100015294 : 2696 -> 2712
~ sub_100015cf8 -> sub_100015d2c : 40 -> 68
CStrings:
+ "btree_level_count"
```
