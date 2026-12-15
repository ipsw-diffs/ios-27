## ContactsPersistence

> `/System/Library/PrivateFrameworks/ContactsPersistence.framework/ContactsPersistence`

```diff

-3846.300.54.0.0
-  __TEXT.__text: 0x4ae00
-  __TEXT.__objc_methlist: 0x52ec
+3846.400.11.0.0
+  __TEXT.__text: 0x4b244
+  __TEXT.__objc_methlist: 0x52fc
   __TEXT.__const: 0xca8
-  __TEXT.__cstring: 0x308f
-  __TEXT.__oslogstring: 0x32ca
+  __TEXT.__cstring: 0x306f
+  __TEXT.__oslogstring: 0x33ba
   __TEXT.__gcc_except_tab: 0x674
   __TEXT.__constg_swiftt: 0x86c
   __TEXT.__swift5_typeref: 0x537

   __TEXT.__swift5_types: 0x54
   __TEXT.__swift5_protos: 0xc
   __TEXT.__swift5_capture: 0x60
-  __TEXT.__unwind_info: 0x15f0
+  __TEXT.__unwind_info: 0x15f8
   __TEXT.__eh_frame: 0x148
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x1c58
+  __DATA_CONST.__const: 0x1c30
   __DATA_CONST.__objc_classlist: 0x4d0
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x108
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3260
+  __DATA_CONST.__objc_selrefs: 0x3270
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x210
   __DATA_CONST.__objc_arraydata: 0x88
-  __DATA_CONST.__got: 0x830
+  __DATA_CONST.__got: 0x838
   __AUTH_CONST.__const: 0x11a0
-  __AUTH_CONST.__cfstring: 0x4060
+  __AUTH_CONST.__cfstring: 0x4040
   __AUTH_CONST.__objc_const: 0xb530
   __AUTH_CONST.__objc_arrayobj: 0x60
   __AUTH_CONST.__objc_intobj: 0xa8

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 2270
+  Functions: 2272
   Symbols:   4177
-  CStrings:  845
+  CStrings:  847
 
Symbols:
+ -[CNCDDatabasePreparationTask cleanUpDuplicateInfoObjectsIfNeeded]
+ -[CNCDDuplicateInfoCleanupMigrator objectIDsToRemove]
+ -[CNCDDuplicateInfoCleanupMigrator setObjectIDsToRemove:]
+ _OBJC_IVAR_$_CNCDDuplicateInfoCleanupMigrator._objectIDsToRemove
+ __os_log_default
- -[CNCDDuplicateInfoCleanupMigrator recordsToRemove]
- -[CNCDDuplicateInfoCleanupMigrator setRecordsToRemove:]
- _OBJC_IVAR_$_CNCDDuplicateInfoCleanupMigrator._recordsToRemove
- ___56-[CNCDDuplicateInfoCleanupMigrator removeInvalidRecords]_block_invoke
- ___block_descriptor_40_e8_32s_e18_v16?0"ABCDInfo"8ls32l8
CStrings:
+ "Found %lu ABCDInfo objects without a container. Will remove them."
+ "Found 1 ABCDInfo object without a container. Will remove it."
+ "Not removing ABCDInfo objects without a container: no store to clean up"
+ "Reusing the existing ABCDInfo of store %{public}@"
+ "Will not create an ABCDInfo: its store is not in the coordinator"
+ "Will not create an ABCDInfo: no container for store %{public}@"
- "Duplicate ABCDInfo objects found. Will remove %lu duplicate instances."
- "Duplicate ABCDInfo objects found. Will remove 1 duplicate instance."
- "recordsToRemove"
- "v16@?0@\"ABCDInfo\"8"
```
