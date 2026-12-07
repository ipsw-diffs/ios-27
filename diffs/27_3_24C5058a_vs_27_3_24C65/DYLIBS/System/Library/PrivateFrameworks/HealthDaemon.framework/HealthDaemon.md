## HealthDaemon

> `/System/Library/PrivateFrameworks/HealthDaemon.framework/HealthDaemon`

```diff

-7027.2.19.2.5
-  __TEXT.__text: 0xd5658c
+7027.2.19.2.6
+  __TEXT.__text: 0xd576a8
   __TEXT.__objc_methlist: 0x4a8fc
   __TEXT.__const: 0x74030
   __TEXT.__dlopen_cstrs: 0x15b
-  __TEXT.__cstring: 0x8fb9a
+  __TEXT.__cstring: 0x8fbb7
   __TEXT.__swift5_typeref: 0x50fd
-  __TEXT.__swift5_capture: 0x27d4
-  __TEXT.__constg_swiftt: 0x4b34
+  __TEXT.__swift5_capture: 0x27d8
+  __TEXT.__constg_swiftt: 0x4b3c
   __TEXT.__swift5_builtin: 0x1cc
   __TEXT.__swift5_reflstr: 0x36f8
   __TEXT.__swift5_fieldmd: 0x397c
   __TEXT.__swift5_assocty: 0xb80
   __TEXT.__swift5_proto: 0x694
   __TEXT.__swift5_types: 0x41c
-  __TEXT.__oslogstring: 0x4c334
+  __TEXT.__oslogstring: 0x4c374
   __TEXT.__swift5_mpenum: 0x30
   __TEXT.__swift5_protos: 0xec
   __TEXT.__swift_as_entry: 0x74

   __TEXT.__swift5_types2: 0x4
   __TEXT.__gcc_except_tab: 0x7bd20
   __TEXT.__ustring: 0xb6
-  __TEXT.__unwind_info: 0x31130
-  __TEXT.__eh_frame: 0x7ec8
+  __TEXT.__unwind_info: 0x31158
+  __TEXT.__eh_frame: 0x7f08
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x1e7a0
+  __DATA_CONST.__const: 0x1e7f0
   __DATA_CONST.__objc_classlist: 0x2e08
   __DATA_CONST.__objc_catlist: 0x538
   __DATA_CONST.__objc_protolist: 0xba0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x18
-  __DATA_CONST.__objc_selrefs: 0x1c880
+  __DATA_CONST.__objc_selrefs: 0x1c888
   __DATA_CONST.__objc_protorefs: 0x330
   __DATA_CONST.__objc_superrefs: 0x1f28
   __DATA_CONST.__objc_arraydata: 0x88c8

   __AUTH_CONST.__objc_arrayobj: 0x2190
   __AUTH_CONST.__objc_doubleobj: 0x3c0
   __AUTH_CONST.__auth_got: 0x4288
-  __AUTH.__objc_data: 0x9f60
+  __AUTH.__objc_data: 0x9f68
   __AUTH.__data: 0x2030
   __DATA.__objc_ivar: 0x4994
   __DATA.__data: 0xa058

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 53314
-  Symbols:   80787
-  CStrings:  14928
+  Functions: 53329
+  Symbols:   80802
+  CStrings:  14930
 
Symbols:
+ -[HDDefaultAuthorizationSchemaProvider _isAuthorizedToReadDataTypeForObject:anchor:authorizationStatus:bundleIdentifier:clientEntitlements:]
+ ___147-[HDDefaultAuthorizationSchemaProvider _objectsByFilteringCorrelatedObjects:anchor:authorizationStatusRecords:bundleIdentifier:clientEntitlements:]_block_invoke
+ ___147-[HDDefaultAuthorizationSchemaProvider _objectsByFilteringCorrelatedObjects:anchor:authorizationStatusRecords:bundleIdentifier:clientEntitlements:]_block_invoke_2
+ ___88-[HDHealthStoreServer remote_cyclingPowerWorkoutZoneConfigurationWrapperWithCompletion:]_block_invoke
+ ___88-[HDHealthStoreServer remote_cyclingPowerWorkoutZoneConfigurationWrapperWithCompletion:]_block_invoke_2
+ ___88-[HDHealthStoreServer remote_setPreferredManualHeartRateZonesForWrapper:withCompletion:]_block_invoke_2
+ ___88-[HDHealthStoreServer remote_setPreferredManualHeartRateZonesForWrapper:withCompletion:]_block_invoke_3
+ ___92-[HDHealthStoreServer remote_setCyclingPowerWorkoutZoneConfigurationWrapper:withCompletion:]_block_invoke
+ ___92-[HDHealthStoreServer remote_setCyclingPowerWorkoutZoneConfigurationWrapper:withCompletion:]_block_invoke_2
+ ___93-[HDHealthStoreServer remote_heartRateWorkoutZoneConfigurationSettingsWrapperWithCompletion:]_block_invoke
+ ___93-[HDHealthStoreServer remote_heartRateWorkoutZoneConfigurationSettingsWrapperWithCompletion:]_block_invoke_2
+ ___96-[HDHealthStoreServer remote_setPreferredHeartRateZoneConfigurationSourceString:withCompletion:]_block_invoke_2
+ ___96-[HDHealthStoreServer remote_setPreferredHeartRateZoneConfigurationSourceString:withCompletion:]_block_invoke_3
+ ___block_descriptor_72_e8_32s40s48s56s64s_e18_B16?0"HKSample"8ls32l8s40l8s48l8s56l8s64l8
+ ___block_descriptor_72_e8_32s40s48s56s64s_e28_"HKObject"16?0"HKObject"8ls32l8s40l8s48l8s56l8s64l8
CStrings:
+ "@\"HKObject\"16@?0@\"HKObject\"8"
+ "[Configuration] Failed to look up read authorization for %@: %@"
```
