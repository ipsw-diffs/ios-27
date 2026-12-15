## APFS

> `/System/Library/PrivateFrameworks/APFS.framework/APFS`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x54754
+3288.80.7.0.0
+  __TEXT.__text: 0x547a4
   __TEXT.__const: 0x8540
-  __TEXT.__cstring: 0xe8e3
+  __TEXT.__cstring: 0xe8f0
   __TEXT.__oslogstring: 0x11b8
   __TEXT.__gcc_except_tab: 0x1c
   __TEXT.__unwind_info: 0x9e8

   - /usr/lib/libutil.dylib
   Functions: 903
   Symbols:   1129
-  CStrings:  1408
+  CStrings:  1409
 
Functions:
~ _btree_node_sanity_check : 900 -> 920
~ _bt_merge_up : 1556 -> 1576
~ _btree_iterate_nodes : 2696 -> 2708
~ _btree_level_count : 40 -> 68
CStrings:
+ "3288.80.7"
+ "btree_level_count"
- "3288.60.11.0.1"
```
