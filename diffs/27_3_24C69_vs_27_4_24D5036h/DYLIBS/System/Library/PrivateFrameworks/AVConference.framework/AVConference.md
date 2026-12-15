## AVConference

> `/System/Library/PrivateFrameworks/AVConference.framework/AVConference`

```diff

-2265.5.2.0.0
-  __TEXT.__text: 0x7fa0c4
+2275.1.1.0.0
+  __TEXT.__text: 0x7fa2d8
   __TEXT.__objc_methlist: 0x3aed8
   __TEXT.__const: 0xcb80
-  __TEXT.__cstring: 0xa3bc4
-  __TEXT.__oslogstring: 0x1459ed
+  __TEXT.__cstring: 0xa3cef
+  __TEXT.__oslogstring: 0x1459f5
   __TEXT.__gcc_except_tab: 0x2e00
   __TEXT.__ustring: 0x2d4
   __TEXT.__dlopen_cstrs: 0x56

   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x78d8
+  __DATA_CONST.__const: 0x7918
   __DATA_CONST.__objc_classlist: 0x14b0
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x508

   __DATA_CONST.__objc_arraydata: 0x27d8
   __DATA_CONST.__got: 0x1de0
   __AUTH_CONST.__const: 0x4588
-  __AUTH_CONST.__cfstring: 0x2a020
+  __AUTH_CONST.__cfstring: 0x2a120
   __AUTH_CONST.__objc_const: 0x6d4a0
   __AUTH_CONST.__weak_auth_got: 0x28
   __AUTH_CONST.__objc_intobj: 0x52f8

   - /usr/lib/libtailspin.dylib
   - /usr/lib/libz.1.dylib
   Functions: 35850
-  Symbols:   42391
-  CStrings:  34505
+  Symbols:   42399
+  CStrings:  34513
 
Symbols:
+ _VCBundlerEnqueueErrorPropagationThreshold
+ _VCRTXSerializationFixThreshold
+ _VCRampUpStuckFixThreshold
+ _VCUplinkOvershootFixThreshold
+ _kVCExperimentEnableBundlerEnqueueErrorPropagation
+ _kVCExperimentEnableRTXSerializationFix
+ _kVCExperimentEnableRampUpStuckFix
+ _kVCExperimentEnableUplinkOvershootFix
Functions:
~ __AVCRateController_ConfigureInternal : 15768 -> 15836
~ __VideoTransmitter_UpdateParametersForABTesting : 1676 -> 1736
~ -[VCSession createMediaQueue] : 1264 -> 1284
~ ___58-[VCSessionParticipantLocal handleActiveConnectionChange:]_block_invoke : 1696 -> 1732
~ -[VCSwitchManager initializeLocalSwitches] : 668 -> 704
~ -[VCControlChannelMultiWay addNewKeyMaterial:] : 196 -> 220
~ _VCExperimentDefinitions_ExperimentConfigurations : 2296 -> 2520
~ +[VCServerBag pullStoreBagKeys] : 6540 -> 6604
CStrings:
+ " [%s] %s:%d SwitchManager: A/B testing turned off - using master local switch: %08X"
+ "2275.1.1"
+ "enableBundlerEnqueueErrorPropagation"
+ "enableRTXSerializationFix"
+ "enableRampUpStuckFix"
+ "enableUplinkOvershootFix"
+ "vc-experiment-bundler-enqueue-error-propagation-threshold"
+ "vc-experiment-rampup-stuck-fix-threshold"
+ "vc-experiment-rtx-serialization-fix-threshold"
+ "vc-experiment-uplink-overshoot-fix-threshold"
- " [%s] %s:%d SwitchManager: Non-seed build - using master local switch: %08X"
- "2265.5.2"
```
