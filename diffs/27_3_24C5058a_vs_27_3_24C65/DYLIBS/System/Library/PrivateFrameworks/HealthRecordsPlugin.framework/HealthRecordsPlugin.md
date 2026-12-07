## HealthRecordsPlugin

> `/System/Library/PrivateFrameworks/HealthRecordsPlugin.framework/HealthRecordsPlugin`

```diff

-7027.2.19.2.5
-  __TEXT.__text: 0xd2e30
-  __TEXT.__objc_methlist: 0x7a9c
+7027.2.19.2.6
+  __TEXT.__text: 0xd3484
+  __TEXT.__objc_methlist: 0x7ab4
   __TEXT.__const: 0xfc0
   __TEXT.__cstring: 0x9cdf
-  __TEXT.__oslogstring: 0x10ae7
+  __TEXT.__oslogstring: 0x10be7
   __TEXT.__gcc_except_tab: 0x1978
   __TEXT.__ustring: 0x7e
   __TEXT.__swift5_typeref: 0x7b9

   __TEXT.__swift_as_ret: 0x60
   __TEXT.__swift_as_cont: 0xc4
   __TEXT.__swift5_protos: 0x18
-  __TEXT.__unwind_info: 0x2e98
-  __TEXT.__eh_frame: 0x1458
+  __TEXT.__unwind_info: 0x2e88
+  __TEXT.__eh_frame: 0x13f8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x2fa0
+  __DATA_CONST.__const: 0x2fa8
   __DATA_CONST.__objc_classlist: 0x468
   __DATA_CONST.__objc_catlist: 0x120
   __DATA_CONST.__objc_protolist: 0x138
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5470
+  __DATA_CONST.__objc_selrefs: 0x5480
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x2d8
   __DATA_CONST.__objc_arraydata: 0x150

   __AUTH_CONST.__const: 0x1b68
   __AUTH_CONST.__cfstring: 0x6940
   __AUTH_CONST.__objc_const: 0xbb28
-  __AUTH_CONST.__objc_intobj: 0x4f8
+  __AUTH_CONST.__objc_intobj: 0x510
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_arrayobj: 0x108
   __AUTH_CONST.__objc_dictobj: 0x50

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3938
-  Symbols:   5672
-  CStrings:  1847
+  Functions: 3940
+  Symbols:   5675
+  CStrings:  1850
 
Symbols:
+ +[HDClinicalDeletedAccountSyncEntity _isOlderVersionTombstone:]
+ +[HDClinicalDeletedAccountSyncEntity _resetExtractionStateForAccountsWithSyncIdentifiers:profile:]
+ ___98+[HDClinicalDeletedAccountSyncEntity _resetExtractionStateForAccountsWithSyncIdentifiers:profile:]_block_invoke
+ ___block_descriptor_48_e8_32s_e25_B16?0"<HDSyncCodable>"8ls32l8
- ___block_descriptor_40_e25_B16?0"<HDSyncCodable>"8l
CStrings:
+ "%{public}@ failed to look up accounts after ignoring tombstones: %{public}@"
+ "%{public}@ failed to reset extracted row ID for account %{public}@: %{public}@"
+ "%{public}@ ignoring tombstone from older build (version %d, reason %ld) for sync identifier %{public}@"
```
