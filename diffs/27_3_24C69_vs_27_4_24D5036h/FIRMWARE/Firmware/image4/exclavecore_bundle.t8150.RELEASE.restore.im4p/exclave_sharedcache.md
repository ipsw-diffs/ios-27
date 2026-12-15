## exclave_sharedcache

> `Firmware/image4/exclavecore_bundle.t8150.RELEASE.restore.im4p/exclave_sharedcache`

### Sections with Same Size but Changed Content

- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types2`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_capture`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_entry`
- `__TEXT.__chain_fixups`
- `__DATA.__mod_init_func`
- `__DATA.__auth_ptr`
- `__DATA.__shared_cache`
- `__DATA.__got`
- `__PDATA.__auth_ptr`
- `__PDATA.__const`
- `__PDATA.__mod_init_func`
- `__PDATA.__data`
- `__PDATA.__shared_cache`

```diff

-1777.60.18.0.1
-  __TEXT.__text: 0x60b8e8
+1777.80.5.0.0
+  __TEXT.__text: 0x60ffb8
   __TEXT.__lcxx_override: 0xe4
-  __TEXT.__cstring: 0x51e21
-  __TEXT.__const: 0x125c94
-  __TEXT.__swift5_typeref: 0x14788
-  __TEXT.__swift5_reflstr: 0x137e8
+  __TEXT.__cstring: 0x51f61
+  __TEXT.__const: 0x125cc4
+  __TEXT.__swift5_typeref: 0x14796
+  __TEXT.__swift5_reflstr: 0x145f8
   __TEXT.__swift5_assocty: 0x8118
-  __TEXT.__swift5_fieldmd: 0x1d39c
-  __TEXT.__constg_swiftt: 0x29060
+  __TEXT.__swift5_fieldmd: 0x1d748
+  __TEXT.__constg_swiftt: 0x2911c
   __TEXT.__swift5_protos: 0x9a0
   __TEXT.__swift5_proto: 0x3fd0
-  __TEXT.__swift5_types: 0x2588
+  __TEXT.__swift5_types: 0x258c
   __TEXT.__swift5_types2: 0x78
   __TEXT.__swift5_builtin: 0x161c
   __TEXT.__swift5_capture: 0x1068

   __TEXT.__term_offsets: 0x0
   __TEXT.__thread_starts: 0x0
   __TEXT.__chain_fixups: 0xb8
-  __TEXT.__eh_frame: 0x36218
-  __DATA.__TIGHTBEAM_VT: 0x8a0
-  __DATA.__TIGHTBEAM: 0x238
-  __DATA.__const: 0x3f748
-  __DATA.__data: 0x19388
+  __TEXT.__eh_frame: 0x36258
+  __DATA.__TIGHTBEAM_VT: 0x8d0
+  __DATA.__TIGHTBEAM: 0x240
+  __DATA.__const: 0x3f8e0
+  __DATA.__data: 0x19448
   __DATA.__mod_init_func: 0x40
   __DATA.__ENDPOINTS: 0x1b6ad
   __DATA.__auth_ptr: 0x2558

   __PDATA.__common: 0x2578
   __DATA_CONST.__mod_init_func: 0x0
   __DATA_CONST.__mod_term_func: 0x0
-  Functions: 23319
+  Functions: 23320
   Symbols:   1
-  CStrings:  7516
+  CStrings:  7525
 
CStrings:
+ " denial notification: "
+ "$JgExclaveIndicatorControllerComponent.ExclaveIndicatorController.init(allowInternalEICSecurityPolicies:isRestore:exAudioArbiter:osLog:exHealthCheck:scAOP:buttonDetection:crashDetection:sepVariables:voiceTriggerEvent:prox:exBrightPIL:bufferArbiter:accessoryIndicatorTimestampGetter:ttrDaemonNotification:requestForwarding:medinaState:cameraControl:altDaemonNotification:exHealthCheckB:altDaemonNotificationB:micViolationNotification:camViolationNotification:)"
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.iPhoneOS.platform/Developer/SDKs/ExclaveCore.iPhoneOS27.4.Internal.sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
+ "/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/ExclavePlatform_exclavecore/xrt/xrt/include/thread.h"
+ "/^sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
+ "/^sdk/System/ExclaveCore/usr/local/standalone/RTKit/usr/include/protocols/mbi_tightbeam_protocol.h"
+ "Failed to notify corerepaird of strobe start for display "
+ "Force Alt Indicator = "
+ "Force Alt Indicator B = "
+ "Force TCON Threshold Exceeded B = "
+ "Notified corerepaird of strobe start for display "
+ "VIOLATION: Denying sensor access until reboot due to MOT violation"
+ "]\n  siriActivatedMic: lookback="
+ "__span_destroy"
+ "ms latencyBuckets=["
+ "ms usedBuckets=["
+ "octopus_force_alt_indicator_b"
+ "octopus_force_tcon_threshold_exceeded_b"
+ "xrt__thread_assign_ecid"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.iPhoneOS.platform/Developer/SDKs/ExclaveCore.iPhoneOS27.3.Internal.sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.iPhoneOS.platform/Developer/SDKs/ExclaveCore.iPhoneOS27.3.Internal.sdk/System/ExclaveCore/usr/local/standalone/RTKit/usr/include/protocols/mbi_tightbeam_protocol.h"
- "/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/ExclaveStackshot_exclavecore/StackshotDelegateComponent/stackshot_delegate.c"
- "Failed to notify corerepaird of strobe start"
- "Notified corerepaird of strobe start"
- "Unexpected L4_Error: %s(%zu) err='L4_Ec_SetId(new_thread->ec, new_thread->thread_info.ecid)'"
- "_span_destroy"
- "_thread_configure"
- "get_thread_info"
- "xrt__thread_context_create"
```
