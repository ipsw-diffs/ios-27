## passd

> `/System/Library/PrivateFrameworks/PassKitCore.framework/passd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1696.3.6.4.0
-  __TEXT.__text: 0x631460
+1696.4.1.2.0
+  __TEXT.__text: 0x631a5c
   __TEXT.__auth_stubs: 0x7d40
-  __TEXT.__objc_stubs: 0x79080
-  __TEXT.__objc_methlist: 0x376ec
+  __TEXT.__objc_stubs: 0x790c0
+  __TEXT.__objc_methlist: 0x37704
   __TEXT.__const: 0x6548
-  __TEXT.__cstring: 0x6b7b4
+  __TEXT.__cstring: 0x6b964
   __TEXT.__objc_classname: 0x8338
   __TEXT.__objc_methtype: 0x14ff2
   __TEXT.__gcc_except_tab: 0x9654
-  __TEXT.__objc_methname: 0xaa0ec
-  __TEXT.__oslogstring: 0x5e07b
+  __TEXT.__objc_methname: 0xaa13c
+  __TEXT.__oslogstring: 0x5e0db
   __TEXT.__ustring: 0x10
   __TEXT.__swift5_typeref: 0x4496
   __TEXT.__constg_swiftt: 0x2808

   __DATA_CONST.__got: 0x4ad0
   __DATA_CONST.__auth_ptr: 0xae8
   __DATA.__objc_const: 0x45da0
-  __DATA.__objc_selrefs: 0x21230
+  __DATA.__objc_selrefs: 0x21240
   __DATA.__objc_ivar: 0x2b94
   __DATA.__objc_data: 0x128d8
   __DATA.__data: 0x8200

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 30118
+  Functions: 30120
   Symbols:   4469
-  CStrings:  36815
+  CStrings:  36825
 
CStrings:
+ "-[PDInAppPaymentService cachedPaymentSheetAttributionForBundleID:type:completion:]"
+ "-[PDPassLibrary _entitlementFilteredPassForProvisioningCredentialHash:]"
+ "-[PDPassLibrary forceImmediateRevocationCheck]"
+ "-[PDPassLibrary getMetadataForFieldWithProperties:handler:]"
+ "-[PDPassLibrary removeAllScheduledActivities]"
+ "-[PDPassLibrary shuffleGroups:]"
+ "-[PDPassLibrary submitVerificationCode:verificationData:forPassWithUniqueID:handler:]"
+ "Notice: %@ ignoring application identifier supplied by a client without private entitlement"
+ "_entitlementFilteredPassForProvisioningCredentialHash:"
+ "_isEntitledToCountPasses"
```
