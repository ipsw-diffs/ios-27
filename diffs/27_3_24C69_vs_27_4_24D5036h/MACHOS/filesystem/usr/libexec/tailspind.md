## tailspind

> `/usr/libexec/tailspind`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`

```diff

-268.1.0.0.0
-  __TEXT.__text: 0xeed4
-  __TEXT.__auth_stubs: 0xcb0
-  __TEXT.__objc_stubs: 0xc20
+268.2.0.0.0
+  __TEXT.__text: 0xf95c
+  __TEXT.__auth_stubs: 0xd10
+  __TEXT.__objc_stubs: 0xc60
   __TEXT.__objc_methlist: 0x254
   __TEXT.__const: 0x140
-  __TEXT.__cstring: 0x1390
+  __TEXT.__cstring: 0x1427
   __TEXT.__gcc_except_tab: 0x318
-  __TEXT.__oslogstring: 0x2b90
+  __TEXT.__oslogstring: 0x2d8b
   __TEXT.__dlopen_cstrs: 0x5c
-  __TEXT.__objc_methname: 0xf20
+  __TEXT.__objc_methname: 0xf45
   __TEXT.__objc_classname: 0x14
   __TEXT.__objc_methtype: 0x119
-  __TEXT.__unwind_info: 0x460
-  __DATA_CONST.__const: 0x4c0
-  __DATA_CONST.__cfstring: 0x880
+  __TEXT.__unwind_info: 0x470
+  __DATA_CONST.__const: 0x4e0
+  __DATA_CONST.__cfstring: 0x900
   __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x8
   __DATA_CONST.__objc_intobj: 0x18
-  __DATA_CONST.__auth_got: 0x668
+  __DATA_CONST.__auth_got: 0x698
   __DATA_CONST.__got: 0x188
   __DATA_CONST.__auth_ptr: 0x8
   __DATA.__objc_const: 0x3c0
-  __DATA.__objc_selrefs: 0x3a8
+  __DATA.__objc_selrefs: 0x3b8
   __DATA.__objc_ivar: 0x44
   __DATA.__objc_data: 0x50
   __DATA.__data: 0x2168
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x5d8
+  __DATA.__bss: 0x5e0
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit

   - /usr/lib/libdscsym.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libtailspin.dylib
-  Functions: 293
-  Symbols:   262
-  CStrings:  526
+  Functions: 301
+  Symbols:   268
+  CStrings:  540
 
Symbols:
+ _NSTemporaryDirectory
+ _fstat
+ _ftruncate
+ _madvise
+ _mkostemp
+ _mmap
+ _munmap
+ _pwrite
- _objc_retain_x24
- _objc_retain_x26
CStrings:
+ "F_FULLFSYNC of the file from %{public}s [%d] failed: %{errno}d"
+ "Lost the lease on the private dump file"
+ "Lost the lease on the private dump file for %{public}s [%d]"
+ "Private dump file was opened by another process, retrying"
+ "Unable to copy tailspin to client file: %d"
+ "Unable to copy tailspin to the file from %{public}s [%d]: %{errno}d"
+ "Unable to create private file: %d"
+ "Unable to save tailspin for %{public}s [%d]: unable to create private file: %{errno}d"
+ "Unable to take a lease on the private dump file, relying on FSIOC_FD_ONLY_OPEN_ONCE: %{errno}d"
+ "client %s [%d] requested for tailspin data but was rejected by the allowlist"
+ "fileSystemRepresentation"
+ "hangtracerd"
+ "mutableCopy"
+ "tailspind-dump.XXXXXX"
```
