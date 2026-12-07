## searchpartyd

> `/usr/libexec/searchpartyd`

### Sections with Same Size but Changed Content

- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_acfuncs`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_entry`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__auth_got`
- `__DATA.__objc_data`

```diff

 449.32.9.13.10
-  __TEXT.__text: 0x1badef0
+  __TEXT.__text: 0x1bbb138
   __TEXT.__auth_stubs: 0xb6b0
-  __TEXT.__objc_stubs: 0x87e0
-  __TEXT.__objc_methlist: 0x4b84
-  __TEXT.__objc_methname: 0x1b7a8
-  __TEXT.__cstring: 0x35cfc
+  __TEXT.__objc_stubs: 0x8a80
+  __TEXT.__objc_methlist: 0x4bb4
+  __TEXT.__objc_methname: 0x1ba28
+  __TEXT.__cstring: 0x3605c
   __TEXT.__objc_classname: 0x51c0
-  __TEXT.__objc_methtype: 0x5e1e
-  __TEXT.__oslogstring: 0x597be
-  __TEXT.__const: 0xa5818
-  __TEXT.__swift5_typeref: 0x28b27
-  __TEXT.__constg_swiftt: 0x25e20
-  __TEXT.__swift5_reflstr: 0x2a2b1
-  __TEXT.__swift5_fieldmd: 0x2b458
+  __TEXT.__objc_methtype: 0x5e5e
+  __TEXT.__oslogstring: 0x59a0e
+  __TEXT.__const: 0xa6258
+  __TEXT.__swift5_typeref: 0x28c2d
+  __TEXT.__constg_swiftt: 0x25f28
+  __TEXT.__swift5_reflstr: 0x2a581
+  __TEXT.__swift5_fieldmd: 0x2b6f0
   __TEXT.__swift5_builtin: 0xa00
-  __TEXT.__swift5_assocty: 0x32d0
-  __TEXT.__swift5_capture: 0x1ba60
-  __TEXT.__swift5_proto: 0x6368
-  __TEXT.__swift5_types: 0x23bc
+  __TEXT.__swift5_assocty: 0x3330
+  __TEXT.__swift5_capture: 0x1bb04
+  __TEXT.__swift5_proto: 0x63ec
+  __TEXT.__swift5_types: 0x23d8
   __TEXT.__swift5_protos: 0x348
-  __TEXT.__swift_as_entry: 0x44d8
-  __TEXT.__swift_as_ret: 0x8fc8
-  __TEXT.__swift_as_cont: 0xf934
+  __TEXT.__swift_as_entry: 0x44f0
+  __TEXT.__swift_as_ret: 0x9014
+  __TEXT.__swift_as_cont: 0xf9c8
   __TEXT.__swift5_acfuncs: 0x49c
   __TEXT.__swift5_mpenum: 0xa80
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__unwind_info: 0x536c8
-  __TEXT.__eh_frame: 0x113410
-  __DATA_CONST.__const: 0x7a458
+  __TEXT.__unwind_info: 0x53d68
+  __TEXT.__eh_frame: 0x113e4c
+  __DATA_CONST.__const: 0x7a958
   __DATA_CONST.__cfstring: 0xa0
   __DATA_CONST.__objc_classlist: 0xa68
   __DATA_CONST.__objc_catlist: 0x10

   __DATA_CONST.__objc_superrefs: 0x38
   __DATA_CONST.__linkguard: 0x15
   __DATA_CONST.__auth_got: 0x5b60
-  __DATA_CONST.__got: 0x4528
-  __DATA_CONST.__auth_ptr: 0x56e0
-  __DATA.__objc_const: 0x21108
-  __DATA.__objc_selrefs: 0x39c8
+  __DATA_CONST.__got: 0x4548
+  __DATA_CONST.__auth_ptr: 0x5708
+  __DATA.__objc_const: 0x21118
+  __DATA.__objc_selrefs: 0x3a88
   __DATA.__objc_ivar: 0x174
   __DATA.__objc_data: 0x4b98
-  __DATA.__data: 0x4ac40
-  __DATA.__bss: 0xbe450
+  __DATA.__data: 0x4ae10
+  __DATA.__bss: 0xbf450
   __DATA.__common: 0x3d90
   - /System/Library/Frameworks/Accounts.framework/Accounts
   - /System/Library/Frameworks/AppIntents.framework/AppIntents

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 74297
-  Symbols:   5818
-  CStrings:  15219
+  Functions: 74509
+  Symbols:   5822
+  CStrings:  15274
 
Symbols:
+ _$s8SPShared19LocalizationUtilityO5TableO13hardwareFaultyA2EmFWC
+ _OBJC_CLASS_$_NSListFormatter
+ _OBJC_CLASS_$_SPAccessoryHardwareFault
+ _OBJC_CLASS_$_SPAccessoryHardwareFaultTemplate
CStrings:
+ " hardwareFaultStatus: "
+ "#Durian: Ignoring state 2 transition for shared beacon %@"
+ "#Durian: didTransitionDeviceToState2: %@ reasons: %{public}@ faults: %{public}@"
+ "#Durian: hardware fault bits beyond reserved range not persisted: %{public}@"
+ "%{public}s Invalid hardwareFaultStatusResponse"
+ "%{public}s hardwareFaultStatus unsupported: %{public}@"
+ "%{public}s hardwareFaultStatus: %{public}s"
+ ".hardwareFaultBit"
+ ".hardwareState2 ("
+ "<HardwareFaultStatus bits: "
+ "<HardwareFaultTemplate title: "
+ "Accessory reports hardware fault: %{public}s"
+ "BeaconManagerService.simulateHardwareFault"
+ "Error showing hardware fault notification for %{private,mask.hash}s, error: %{public}@."
+ "Posting hardware fault notification for %{private,mask.hash}s."
+ "Simulating hardwareFaultStatus: %ld after %lds"
+ "WARNING_ITEM_HARDWARE_FAULT_SUBTITLE"
+ "WARNING_ITEM_HARDWARE_FAULT_TITLE"
+ "com.apple.findmy.hardwarefault"
+ "com.apple.icloud.searchpartyd.item.hardwareFault"
+ "detailedSubtitle"
+ "faultIdentifier"
+ "faultType"
+ "faults"
+ "findMyAccessoryManager:didDisableDevice:withReasons:faults:"
+ "findMyAccessoryManager:didTransitionDeviceToState2:withReasons:faults:"
+ "hardwareFault beacon: %{private,mask.hash}s state2: %{bool}d status: %u title: %{public}s"
+ "hardwareFaultReasons"
+ "hardwareFaultStatus"
+ "hardwareFaultTemplate"
+ "hardwareFaultTitle"
+ "hashedAccessorySerialNumber"
+ "isFatal"
+ "localizedStringByJoiningStrings:"
+ "setDetailedSubtitle:"
+ "setFaultIdentifier:"
+ "setFaultType:"
+ "setFaults:"
+ "setHardwareFaultDetailedSubtitle:"
+ "setHardwareFaultState2:"
+ "setHardwareFaultStatus:"
+ "setHardwareFaultSubtitle:"
+ "setHardwareFaultTemplate:"
+ "setHardwareFaultTitle:"
+ "setIsFatal:"
+ "setSubtitle:"
+ "simulateHardwareFault faults: %u state2: %{bool}d beacon: %{private,mask.hash}s"
+ "simulateHardwareFault:onBeacon:state2:completion:"
+ "simulatePairingHardwareFault"
+ "simulatePairingHardwareFaultDelay"
+ "subtitle"
+ "v40@0:8I16@\"NSUUID\"20B28@?<v@?@\"NSError\">32"
+ "v40@0:8I16@20B28@?32"
+ "v44@0:8@\"CLFindMyAccessoryManager\"16@\"NSUUID\"24Q32I40"
+ "v44@0:8@16@24Q32I40"
```
