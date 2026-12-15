## SpringBoard

> `/System/Library/DataClassMigrators/SpringBoard.migrator/SpringBoard`

### Sections with Same Size but Changed Content

- `__TEXT.__gcc_except_tab`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-4637.2.17.111.0
-  __TEXT.__text: 0xfde4
+4637.3.4.101.0
+  __TEXT.__text: 0xfe18
   __TEXT.__auth_stubs: 0x6c0
-  __TEXT.__objc_stubs: 0x1e00
-  __TEXT.__objc_methlist: 0x714
+  __TEXT.__objc_stubs: 0x1d80
+  __TEXT.__objc_methlist: 0x71c
   __TEXT.__const: 0x140
   __TEXT.__cstring: 0x193e
-  __TEXT.__objc_methname: 0x1e1d
-  __TEXT.__oslogstring: 0x17e9
+  __TEXT.__objc_methname: 0x1de2
+  __TEXT.__oslogstring: 0x17e6
   __TEXT.__objc_classname: 0x141
   __TEXT.__objc_methtype: 0x389
   __TEXT.__gcc_except_tab: 0x14c
-  __TEXT.__unwind_info: 0x2b0
+  __TEXT.__unwind_info: 0x2a8
   __DATA_CONST.__const: 0x16f8
   __DATA_CONST.__cfstring: 0xf20
   __DATA_CONST.__objc_classlist: 0x48

   __DATA_CONST.__auth_got: 0x370
   __DATA_CONST.__got: 0x240
   __DATA.__objc_const: 0xe10
-  __DATA.__objc_selrefs: 0x900
+  __DATA.__objc_selrefs: 0x8e8
   __DATA.__objc_ivar: 0x5c
   __DATA.__objc_data: 0x2d0
   __DATA.__data: 0x128

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 683
+  Functions: 686
   Symbols:   405
-  CStrings:  762
+  CStrings:  759
 
Symbols:
+ _OBJC_CLASS_$_NSDate
- _OBJC_CLASS_$_FBSDeviceEmulationConfiguration
CStrings:
+ "%{public}@: Failed to securely decode legacy shortcut data: %{public}@"
+ "_savedPlistFromDataStore"
+ "setWithObjects:"
+ "unarchivedObjectOfClasses:fromData:error:"
- "Unable to create redacted display configuration: %@ from configuration:%@"
- "buildConfigurationWithError:"
- "emulatedDeviceBounds"
- "hasEmulatedDeviceBounds"
- "isEmulatedDevice"
- "isMainRootDisplay"
- "safeArchivedObjectForKey:ofType:"
```
