## slurpAPFSMeta

> `/System/Library/Filesystems/apfs.fs/slurpAPFSMeta`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x38340
+3288.80.7.0.0
+  __TEXT.__text: 0x38390
   __TEXT.__auth_stubs: 0x830
-  __TEXT.__cstring: 0x919a
+  __TEXT.__cstring: 0x91ac
   __TEXT.__const: 0x1b0
   __TEXT.__unwind_info: 0x6b8
   __DATA_CONST.__const: 0x470

   - /usr/lib/libSystem.B.dylib
   Functions: 536
   Symbols:   144
-  CStrings:  782
+  CStrings:  783
 
Functions:
~ sub_10000b0b4 : 900 -> 920
~ sub_100012b90 -> sub_100012ba4 : 1584 -> 1600
~ sub_100014848 -> sub_10001486c : 2696 -> 2712
~ sub_1000152d0 -> sub_100015304 : 40 -> 68
CStrings:
+ "btree_level_count"
```
