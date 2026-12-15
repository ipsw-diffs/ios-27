## apfs_iosd

> `/System/Library/Filesystems/apfs.fs/apfs_iosd`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x3424c
+3288.80.7.0.0
+  __TEXT.__text: 0x342bc
   __TEXT.__auth_stubs: 0xaa0
-  __TEXT.__cstring: 0x682f
+  __TEXT.__cstring: 0x6841
   __TEXT.__const: 0x350
   __TEXT.__oslogstring: 0x13e0
   __TEXT.__unwind_info: 0x660

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libutil.dylib
-  Functions: 564
+  Functions: 565
   Symbols:   198
-  CStrings:  756
+  CStrings:  757
 
CStrings:
+ "btree_level_count"
```
