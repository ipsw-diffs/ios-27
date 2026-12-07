## SpringBoard

> `/System/Library/DataClassMigrators/SpringBoard.migrator/SpringBoard`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__gcc_except_tab`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-4637.2.17.107.0
-  __TEXT.__text: 0xfc00
+4637.2.17.110.0
+  __TEXT.__text: 0xfde4
   __TEXT.__auth_stubs: 0x6c0
-  __TEXT.__objc_stubs: 0x1d60
+  __TEXT.__objc_stubs: 0x1e00
   __TEXT.__objc_methlist: 0x714
   __TEXT.__const: 0x140
   __TEXT.__cstring: 0x193e
-  __TEXT.__objc_methname: 0x1db0
-  __TEXT.__oslogstring: 0x179f
+  __TEXT.__objc_methname: 0x1e1d
+  __TEXT.__oslogstring: 0x17e9
   __TEXT.__objc_classname: 0x141
   __TEXT.__objc_methtype: 0x389
   __TEXT.__gcc_except_tab: 0x14c
-  __TEXT.__unwind_info: 0x2a8
+  __TEXT.__unwind_info: 0x2b0
   __DATA_CONST.__const: 0x16f8
   __DATA_CONST.__cfstring: 0xf20
   __DATA_CONST.__objc_classlist: 0x48

   __DATA_CONST.__objc_dictobj: 0x28
   __DATA_CONST.__objc_arrayobj: 0x30
   __DATA_CONST.__auth_got: 0x370
-  __DATA_CONST.__got: 0x238
+  __DATA_CONST.__got: 0x240
   __DATA.__objc_const: 0xe10
-  __DATA.__objc_selrefs: 0x8d8
+  __DATA.__objc_selrefs: 0x900
   __DATA.__objc_ivar: 0x5c
   __DATA.__objc_data: 0x2d0
   __DATA.__data: 0x128

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 682
-  Symbols:   404
-  CStrings:  756
+  Functions: 683
+  Symbols:   405
+  CStrings:  762
 
Symbols:
+ _OBJC_CLASS_$_FBSDeviceEmulationConfiguration
CStrings:
+ "Unable to create redacted display configuration: %@ from configuration:%@"
+ "buildConfigurationWithError:"
+ "emulatedDeviceBounds"
+ "hasEmulatedDeviceBounds"
+ "isEmulatedDevice"
+ "isMainRootDisplay"
```
