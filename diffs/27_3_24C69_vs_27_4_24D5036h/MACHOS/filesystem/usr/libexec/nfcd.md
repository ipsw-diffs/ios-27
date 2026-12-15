## nfcd

> `/usr/libexec/nfcd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-372.6.0.0.0
-  __TEXT.__text: 0x1ee370
-  __TEXT.__auth_stubs: 0x1930
+373.2.1.0.0
+  __TEXT.__text: 0x1ee66c
+  __TEXT.__auth_stubs: 0x1940
   __TEXT.__delay_stubs: 0x540
   __TEXT.__delay_helper: 0x1760
   __TEXT.__objc_stubs: 0xe3a0
-  __TEXT.__objc_methlist: 0x9fcc
+  __TEXT.__objc_methlist: 0xa014
   __TEXT.__const: 0x143c
-  __TEXT.__cstring: 0x230f5
-  __TEXT.__oslogstring: 0x20c6a
-  __TEXT.__objc_classname: 0x1d7c
+  __TEXT.__cstring: 0x23143
+  __TEXT.__oslogstring: 0x20c95
+  __TEXT.__objc_classname: 0x1d9b
   __TEXT.__objc_methname: 0x15fb1
   __TEXT.__objc_methtype: 0x4e60
-  __TEXT.__unwind_info: 0x2d28
+  __TEXT.__unwind_info: 0x2d38
   __DATA_CONST.__const: 0x9b40
-  __DATA_CONST.__cfstring: 0x11800
-  __DATA_CONST.__objc_classlist: 0x658
+  __DATA_CONST.__cfstring: 0x11820
+  __DATA_CONST.__objc_classlist: 0x660
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x390
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x1d8
-  __DATA_CONST.__objc_superrefs: 0x488
-  __DATA_CONST.__objc_intobj: 0x7dd0
+  __DATA_CONST.__objc_superrefs: 0x490
+  __DATA_CONST.__objc_intobj: 0x7de8
   __DATA_CONST.__objc_arraydata: 0x1ea0
   __DATA_CONST.__objc_dictobj: 0x1090
   __DATA_CONST.__objc_arrayobj: 0x378
-  __DATA_CONST.__auth_got: 0xd48
-  __DATA_CONST.__got: 0x9f8
+  __DATA_CONST.__auth_got: 0xd50
+  __DATA_CONST.__got: 0x9e8
   __DATA_CONST.__auth_ptr: 0x18
-  __DATA.__objc_const: 0x152e0
+  __DATA.__objc_const: 0x15370
   __DATA.__objc_selrefs: 0x4d00
   __DATA.__objc_ivar: 0x1194
-  __DATA.__objc_data: 0x3f70
+  __DATA.__objc_data: 0x3fc0
   __DATA.__data: 0x2ba0
   __DATA.__bss: 0x2e0
   __DATA.__common: 0x18

   - /usr/lib/libTelephonyBasebandDynamic.dylib
   - /usr/lib/libnfshared.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 4349
-  Symbols:   683
-  CStrings:  11575
+  Functions: 4354
+  Symbols:   684
+  CStrings:  11579
 
Symbols:
+ _NFUseUnrestrictedThermalMonitor
CStrings:
+ "%{public}s:%i Using unrestricted mechanism"
+ "-[NFUnrestrictedReaderRestrictor initWithThermalMonitor:delegate:]"
+ "LogL1DPC"
+ "NFCD built from (B&I) Stockholm_Base-373.2.1"
+ "NFUnrestrictedReaderRestrictor"
- "NFCD built from (B&I) Stockholm_Base-372.6"
```
