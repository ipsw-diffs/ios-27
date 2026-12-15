## com.apple.fskit.apfs

> `/System/Library/ExtensionKit/Extensions/com.apple.fskit.apfs.appex/com.apple.fskit.apfs`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__swift5_entry`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_proto`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0xe58e0
+3288.80.7.0.0
+  __TEXT.__text: 0xe5930
   __TEXT.__auth_stubs: 0x1050
   __TEXT.__objc_stubs: 0x1240
   __TEXT.__objc_methlist: 0x83c
   __TEXT.__const: 0x8bb0
-  __TEXT.__cstring: 0x3b8d0
+  __TEXT.__cstring: 0x3b8dd
   __TEXT.__objc_methname: 0x1eb1
   __TEXT.__oslogstring: 0x1dd3
   __TEXT.__objc_classname: 0x13d

   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 3290
   Symbols:   1568
-  CStrings:  5388
+  CStrings:  5389
 
Functions:
~ _btree_node_sanity_check : 900 -> 920
~ sub_100056820 -> sub_100056834 : 1556 -> 1576
~ _btree_iterate_nodes : 2720 -> 2732
~ _btree_level_count : 40 -> 68
CStrings:
+ "3288.80.7"
+ "btree_level_count"
- "3288.60.11.0.1"
```
