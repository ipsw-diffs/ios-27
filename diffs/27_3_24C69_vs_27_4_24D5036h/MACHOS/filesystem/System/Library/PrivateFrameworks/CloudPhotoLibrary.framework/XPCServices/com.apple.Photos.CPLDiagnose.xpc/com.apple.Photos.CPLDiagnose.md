## com.apple.Photos.CPLDiagnose

> `/System/Library/PrivateFrameworks/CloudPhotoLibrary.framework/XPCServices/com.apple.Photos.CPLDiagnose.xpc/com.apple.Photos.CPLDiagnose`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methtype`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-922.0.105.0.0
-  __TEXT.__text: 0x1e378
-  __TEXT.__auth_stubs: 0xf60
-  __TEXT.__objc_stubs: 0x4380
-  __TEXT.__objc_methlist: 0x1f50
+930.0.120.0.0
+  __TEXT.__text: 0x1e9dc
+  __TEXT.__auth_stubs: 0xfa0
+  __TEXT.__objc_stubs: 0x43e0
+  __TEXT.__objc_methlist: 0x1f70
   __TEXT.__const: 0xa0
-  __TEXT.__gcc_except_tab: 0x3f0
+  __TEXT.__gcc_except_tab: 0x3fc
   __TEXT.__oslogstring: 0x6f7
-  __TEXT.__cstring: 0x700e
-  __TEXT.__objc_methname: 0x4eed
+  __TEXT.__cstring: 0x7108
+  __TEXT.__objc_methname: 0x4f70
   __TEXT.__objc_classname: 0x29b
   __TEXT.__objc_methtype: 0xaca
-  __TEXT.__unwind_info: 0x708
+  __TEXT.__unwind_info: 0x718
   __DATA_CONST.__const: 0xc60
-  __DATA_CONST.__cfstring: 0x6260
+  __DATA_CONST.__cfstring: 0x6320
   __DATA_CONST.__objc_classlist: 0x98
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x70

   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x88
   __DATA_CONST.__objc_intobj: 0x18
-  __DATA_CONST.__objc_arraydata: 0x1d0
-  __DATA_CONST.__objc_arrayobj: 0x120
-  __DATA_CONST.__auth_got: 0x7c0
+  __DATA_CONST.__objc_arraydata: 0x1e0
+  __DATA_CONST.__objc_arrayobj: 0x138
+  __DATA_CONST.__auth_got: 0x7e0
   __DATA_CONST.__got: 0x300
   __DATA_CONST.__auth_ptr: 0x10
-  __DATA.__objc_const: 0x2b80
-  __DATA.__objc_selrefs: 0x1460
-  __DATA.__objc_ivar: 0x214
+  __DATA.__objc_const: 0x2be8
+  __DATA.__objc_selrefs: 0x1478
+  __DATA.__objc_ivar: 0x21c
   __DATA.__objc_data: 0x5f0
   __DATA.__data: 0x558
   __DATA.__bss: 0x100

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libsysdiagnose.dylib
-  Functions: 705
-  Symbols:   396
-  CStrings:  2028
+  Functions: 710
+  Symbols:   400
+  CStrings:  2041
 
Symbols:
+ _fchown
+ _fcntl
+ _fdopen
+ _fstat
+ _lstat
- _chown
CStrings:
+ "/tmp"
+ "/var"
+ "Refusing to use %@: not a directory we created"
+ "Refusing to write archive at path %@: not a sole-owned regular file we created"
+ "TQ,R,N,V_archiveInode"
+ "Ti,R,N,V_archiveDevice"
+ "_archiveDevice"
+ "_archiveInode"
+ "_validateOutputFolderIdentity"
+ "a"
+ "archive identity was never captured at creation time"
+ "archive path no longer refers to the sole-owned regular file we created"
+ "archiveDevice"
+ "archiveInode"
- "  Failed: %s"
```
