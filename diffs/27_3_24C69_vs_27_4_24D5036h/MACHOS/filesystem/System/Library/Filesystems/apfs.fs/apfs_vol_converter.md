## apfs_vol_converter

> `/System/Library/Filesystems/apfs.fs/apfs_vol_converter`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x5ae70
+3288.80.7.0.0
+  __TEXT.__text: 0x5aec0
   __TEXT.__auth_stubs: 0xa30
   __TEXT.__init_offsets: 0x4
   __TEXT.__const: 0x7a0
-  __TEXT.__cstring: 0x120c2
+  __TEXT.__cstring: 0x120cf
   __TEXT.__gcc_except_tab: 0x6ec
   __TEXT.__unwind_info: 0xcf8
   __DATA_CONST.__const: 0xb70

   - /usr/lib/libutil.dylib
   Functions: 917
   Symbols:   191
-  CStrings:  1618
+  CStrings:  1619
 
Functions:
~ sub_10001f5b4 : 900 -> 920
~ sub_100027984 -> sub_100027998 : 1584 -> 1600
~ sub_10002a034 -> sub_10002a058 : 2696 -> 2712
~ sub_10002aabc -> sub_10002aaf0 : 40 -> 68
CStrings:
+ "3288.80.7"
+ "btree_level_count"
- "3288.60.11.0.1"
```
