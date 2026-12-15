## livefiles_hfs.dylib

> `/System/Library/PrivateFrameworks/UserFS.framework/PlugIns/livefiles_hfs.dylib`

```diff

-753.60.5.0.0
-  __TEXT.__text: 0x3e288
+753.80.3.0.0
+  __TEXT.__text: 0x3e34c
   __TEXT.__const: 0x4e70
-  __TEXT.__oslogstring: 0x618c
+  __TEXT.__oslogstring: 0x61b2
   __TEXT.__cstring: 0x2743
   __TEXT.__unwind_info: 0x6d8
   __TEXT.__auth_stubs: 0x0

   - /usr/lib/libSystem.B.dylib
   Functions: 678
   Symbols:   646
-  CStrings:  766
+  CStrings:  767
 
Functions:
~ _GetBTreeBlock : 396 -> 424
~ _journal_open : 3816 -> 3916
~ _size_up_tbuffer : 356 -> 376
~ _journal_modify_block_end : 1408 -> 1456
CStrings:
+ "jnl: open: jhdr_size looks bad (%d) \n"
```
