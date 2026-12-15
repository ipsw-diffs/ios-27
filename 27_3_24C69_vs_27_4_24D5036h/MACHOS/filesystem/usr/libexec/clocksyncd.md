## clocksyncd

> `/usr/libexec/clocksyncd`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`
- `__TEXT.__gcc_except_tab`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1510.9.0.0.0
-  __TEXT.__text: 0x3bab4
-  __TEXT.__auth_stubs: 0xd70
+1530.1.0.0.0
+  __TEXT.__text: 0x3bbcc
+  __TEXT.__auth_stubs: 0xd60
   __TEXT.__objc_stubs: 0x5a80
-  __TEXT.__objc_methlist: 0x368c
+  __TEXT.__objc_methlist: 0x36a4
   __TEXT.__const: 0x129
   __TEXT.__cstring: 0x2a3d
   __TEXT.__oslogstring: 0x5b02
   __TEXT.__gcc_except_tab: 0x1ab4
-  __TEXT.__objc_methname: 0x91b0
+  __TEXT.__objc_methname: 0x91f9
   __TEXT.__objc_classname: 0x508
-  __TEXT.__objc_methtype: 0x1925
-  __TEXT.__unwind_info: 0xea0
+  __TEXT.__objc_methtype: 0x193e
+  __TEXT.__unwind_info: 0xea8
   __DATA_CONST.__const: 0x968
   __DATA_CONST.__cfstring: 0x1f80
   __DATA_CONST.__objc_classlist: 0x168

   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x188
   __DATA_CONST.__objc_intobj: 0x48
-  __DATA_CONST.__auth_got: 0x6d0
+  __DATA_CONST.__auth_got: 0x6c8
   __DATA_CONST.__got: 0x288
   __DATA_CONST.__auth_ptr: 0x110
   __DATA.__objc_const: 0x6a28
-  __DATA.__objc_selrefs: 0x1da8
+  __DATA.__objc_selrefs: 0x1db8
   __DATA.__objc_ivar: 0x514
   __DATA.__objc_data: 0xe10
   __DATA.__data: 0x5a8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1538
-  Symbols:   287
-  CStrings:  2480
+  Functions: 1541
+  Symbols:   286
+  CStrings:  2484
 
Symbols:
- _objc_retain_x10
CStrings:
+ "1530.1"
+ "@24@0:8S16B20"
+ "B20@0:8S16"
+ "portWithPortNumber:waitForRegistration:"
+ "waitForRegistrationOfPortNumber:"
- "1510.9"
```
