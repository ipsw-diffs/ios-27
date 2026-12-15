## restorecameraispd

> `/usr/libexec/restorecameraispd`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-20.207.0.0.0
-  __TEXT.__text: 0x1d924
+20.306.2.0.0
+  __TEXT.__text: 0x1da8c
   __TEXT.__auth_stubs: 0xfb0
   __TEXT.__objc_stubs: 0x4a0
   __TEXT.__const: 0x16e0
-  __TEXT.__cstring: 0x350a
-  __TEXT.__gcc_except_tab: 0x4b4
-  __TEXT.__oslogstring: 0x237c
+  __TEXT.__cstring: 0x350c
+  __TEXT.__gcc_except_tab: 0x4d8
+  __TEXT.__oslogstring: 0x236f
   __TEXT.__objc_methname: 0x32c
-  __TEXT.__unwind_info: 0x578
+  __TEXT.__unwind_info: 0x588
   __DATA_CONST.__const: 0x80b8
   __DATA_CONST.__cfstring: 0x1620
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_arrayobj: 0x18
   __DATA_CONST.__auth_got: 0x7e8
   __DATA_CONST.__got: 0x148
-  __DATA_CONST.__auth_ptr: 0x20
+  __DATA_CONST.__auth_ptr: 0x28
   __DATA.__objc_selrefs: 0x128
   __DATA.__data: 0x5ace88
   __DATA.__common: 0x7

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 430
+  Functions: 431
   Symbols:   303
   CStrings:  653
 
CStrings:
+ "%s: CloseInterfaceToSavageCam without a matching open\n"
+ "20.306.2"
- "20.207"
- "ISP still in use by another session; keeping shared interface open\n"
```
