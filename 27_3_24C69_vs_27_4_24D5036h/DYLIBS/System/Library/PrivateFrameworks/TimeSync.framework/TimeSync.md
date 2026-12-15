## TimeSync

> `/System/Library/PrivateFrameworks/TimeSync.framework/TimeSync`

```diff

-1510.9.0.0.0
-  __TEXT.__text: 0x59e60
-  __TEXT.__objc_methlist: 0x6e14
+1530.1.0.0.0
+  __TEXT.__text: 0x5a1c4
+  __TEXT.__objc_methlist: 0x6e5c
   __TEXT.__const: 0x2a0
   __TEXT.__oslogstring: 0x4ca2
   __TEXT.__cstring: 0x83d8
   __TEXT.__gcc_except_tab: 0x1038
-  __TEXT.__unwind_info: 0x1ae8
+  __TEXT.__unwind_info: 0x1b10
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0xa0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2818
+  __DATA_CONST.__objc_selrefs: 0x2830
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x3a8
   __DATA_CONST.__objc_arraydata: 0x10

   __AUTH_CONST.__objc_const: 0xde08
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_intobj: 0x30
-  __AUTH_CONST.__auth_got: 0x4e8
+  __AUTH_CONST.__auth_got: 0x4e0
   __DATA.__objc_ivar: 0x964
   __DATA.__data: 0x1
   __DATA.__bss: 0x98

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 2921
-  Symbols:   4469
+  Functions: 2928
+  Symbols:   4474
   CStrings:  1268
 
Symbols:
+ -[TSDCgPTPClock portWithPortNumber:waitForRegistration:]
+ -[TSDCgPTPClock waitForRegistrationOfPortNumber:]
+ -[TSgPTPClock portWithPortNumber:waitForRegistration:]
+ -[TSgPTPClock waitForPortRegistration:]
+ -[_TSF_TSDgPTPClock portWithPortNumber:waitForRegistration:]
+ -[_TSF_TSDgPTPClock waitForRegistrationOfPortNumber:]
+ GCC_except_table47
+ GCC_except_table50
+ GCC_except_table63
+ __waitForPortServiceWithNumber
- GCC_except_table45
- GCC_except_table57
- GCC_except_table60
- GCC_except_table66
- _objc_retain_x10
```
