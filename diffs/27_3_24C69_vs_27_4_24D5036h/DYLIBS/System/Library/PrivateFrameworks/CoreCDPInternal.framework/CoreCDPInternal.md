## CoreCDPInternal

> `/System/Library/PrivateFrameworks/CoreCDPInternal.framework/CoreCDPInternal`

```diff

-448.250.5.0.0
-  __TEXT.__text: 0x925bc
-  __TEXT.__objc_methlist: 0x589c
+448.375.1.0.0
+  __TEXT.__text: 0x93864
+  __TEXT.__objc_methlist: 0x58e4
   __TEXT.__const: 0x888
-  __TEXT.__oslogstring: 0x1550e
+  __TEXT.__oslogstring: 0x1592e
   __TEXT.__cstring: 0xf025
   __TEXT.__gcc_except_tab: 0xb94
   __TEXT.__dlopen_cstrs: 0xb0

   __TEXT.__swift_as_entry: 0x60
   __TEXT.__swift_as_ret: 0x58
   __TEXT.__swift_as_cont: 0x68
-  __TEXT.__unwind_info: 0x1f00
+  __TEXT.__unwind_info: 0x1f40
   __TEXT.__eh_frame: 0x918
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x2770
+  __DATA_CONST.__const: 0x27e8
   __DATA_CONST.__objc_classlist: 0x2a0
   __DATA_CONST.__objc_catlist: 0x40
   __DATA_CONST.__objc_protolist: 0x188
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3aa0
+  __DATA_CONST.__objc_selrefs: 0x3ae8
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x168
   __DATA_CONST.__objc_arraydata: 0x150
-  __DATA_CONST.__got: 0x11a0
+  __DATA_CONST.__got: 0x11b0
   __AUTH_CONST.__const: 0xb50
   __AUTH_CONST.__cfstring: 0x9e60
-  __AUTH_CONST.__objc_const: 0x102b0
+  __AUTH_CONST.__objc_const: 0x102b8
   __AUTH_CONST.__objc_intobj: 0x180
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH_CONST.__objc_dictobj: 0x28

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3245
-  Symbols:   4268
-  CStrings:  2921
+  Functions: 3266
+  Symbols:   4284
+  CStrings:  2935
 
Symbols:
+ -[CDPDClientHandler createDBRRecordForPasskeyWithContext:request:completion:]
+ -[CDPDPCSController _registerPasskeyWithCredentialID:prfOutput:force:allowRenewal:completion:]
+ -[CDPDPCSController _renewCredentialsAndRetryPasskeyWithCredentialID:prfOutput:force:originalError:completion:]
+ -[CDPDPCSController createDBRRecordForPasskeyWithCredentialID:prfOutput:force:completion:]
+ -[CDPDStateMachine _confirmPDPRepair:fallbackError:completion:]
+ GCC_except_table33
+ ___111-[CDPDPCSController _renewCredentialsAndRetryPasskeyWithCredentialID:prfOutput:force:originalError:completion:]_block_invoke
+ ___54-[CDPDStateMachine _attemptPDPFallbackWithCompletion:]_block_invoke_3
+ ___56-[CDPDStateMachine _attemptPDPFallbackForProximityFlow:]_block_invoke_2
+ ___63-[CDPDStateMachine _confirmPDPRepair:fallbackError:completion:]_block_invoke
+ ___77-[CDPDClientHandler createDBRRecordForPasskeyWithContext:request:completion:]_block_invoke
+ ___94-[CDPDPCSController _registerPasskeyWithCredentialID:prfOutput:force:allowRenewal:completion:]_block_invoke
+ ___block_descriptor_56_e8_32s40bs48bs_e37_v32?0Q8"NSDictionary"16"NSError"24ls40l8s32l8s48l8
+ ___block_descriptor_65_e8_32s40s48s56bs_e17_v16?0"NSError"8ls56l8s32l8s40l8s48l8
+ ___block_descriptor_66_e8_32s40s48s56bs_e28_v24?0"NSData"8"NSError"16ls32l8s40l8s48l8s56l8
+ _kCDPAnalyticsPasskeyRecordCreationEvent
+ _kCDPAnalyticsPasskeyRecordCreationStartEvent
- GCC_except_table31
CStrings:
+ "%@: Missing DSID. Passkey recovery record creation is not possible."
+ "%@: Missing credential ID or PRF value. Passkey recovery record creation is not possible."
+ "CDPDStateMachine: DBR setup succeeded but the record still needs repair (state: %lu)"
+ "CDPDStateMachine: DBR setup succeeded but validate skipped the staleness check, the record is unconfirmed"
+ "CDPDStateMachine: DBRServerRecreationTestSkipSetup is set, skipping post-Octagon PDP setup"
+ "CDPDStateMachine: Post-repair validate could not run (%@), keeping the setup result"
+ "Creating passkey recovery record for PDP eligible user (state: %lu), force=%{BOOL}d..."
+ "Denying access to passkey recovery record creation, missing entitlements."
+ "Finished passkey recovery record creation with salt length=%lu error=%@"
+ "PCS returned no salt for the passkey record"
+ "Passkey record creation failed with authentication error: %@"
+ "Passkey record creation failed: %@"
+ "Passkey record creation refused with an authentication error, renewing: %@"
+ "Passkey recovery record creation requires PDP eligible state, current state: %lu"
```
