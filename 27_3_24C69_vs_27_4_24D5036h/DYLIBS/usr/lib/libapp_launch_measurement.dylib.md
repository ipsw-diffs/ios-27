## libapp_launch_measurement.dylib

> `/usr/lib/libapp_launch_measurement.dylib`

```diff

-32.0.0.0.0
-  __TEXT.__text: 0x4260
-  __TEXT.__const: 0x90
-  __TEXT.__cstring: 0x4d2
-  __TEXT.__oslogstring: 0xa72
-  __TEXT.__unwind_info: 0x158
+35.0.0.0.0
+  __TEXT.__text: 0x4c70
+  __TEXT.__const: 0xf8
+  __TEXT.__cstring: 0x53e
+  __TEXT.__oslogstring: 0xccb
+  __TEXT.__unwind_info: 0x178
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_methname: 0x0
-  __DATA_CONST.__const: 0x230
+  __DATA_CONST.__const: 0x270
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x30
+  __DATA_CONST.__objc_selrefs: 0x38
   __DATA_CONST.__got: 0x0
-  __AUTH_CONST.__const: 0x100
-  __AUTH_CONST.__cfstring: 0x80
+  __AUTH_CONST.__const: 0x180
+  __AUTH_CONST.__cfstring: 0xc0
   __AUTH_CONST.__auth_got: 0x0
-  __DATA.__bss: 0xc0
+  __DATA.__data: 0x10
+  __DATA.__bss: 0xec
   __DATA_DIRTY.__data: 0x1
   __DATA_DIRTY.__bss: 0x360
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /System/Library/PrivateFrameworks/RunningBoardServices.framework/RunningBoardServices
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 105
-  Symbols:   202
-  CStrings:  103
+  Functions: 123
+  Symbols:   234
+  CStrings:  118
 
Symbols:
+ _CFPreferencesGetAppIntegerValue
+ ___alm_begin_layout_quiescence_observation_block_invoke
+ ___alm_layout_quiescence_arm_block_invoke
+ ___alm_layout_quiescence_arm_block_invoke_2
+ ___alm_layout_quiescence_arm_block_invoke_3
+ ___alm_layout_quiescence_schedule_quiet_check_block_invoke
+ ___alm_layout_quiescence_stop_block_invoke
+ ___block_descriptor_32_e5_v8?0l
+ ___block_descriptor_36_e5_v8?0l
+ _alm_begin_layout_quiescence_observation
+ _alm_is_inferred_extended_launch_enabled
+ _alm_is_layout_quiescence_active
+ _alm_layout_quiescence_arm
+ _alm_layout_quiescence_finalize
+ _alm_layout_quiescence_schedule_quiet_check
+ _alm_layout_quiescence_stop
+ _alm_layout_quiet_pref_ns
+ _alm_reset_layout_quiescence
+ _alm_set_inferred_extended_launch_override_debug
+ _kCFPreferencesCurrentApplication
+ _libapp_launch_measurementVersionNumber
+ _libapp_launch_measurementVersionString
+ _objc_getClass
+ _s_commit_begin_mct
+ _s_first_quiet_ns
+ _s_last_layout_mct
+ _s_layout_count
+ _s_layout_q_active
+ _s_layout_qsp_id
+ _s_observation_epoch
+ _s_quiet_generation
+ _s_quiet_ns
CStrings:
+ " BAILED=yes Capped=yes LayoutCommits=%u"
+ " BAILED=yes LayoutCommits=%u"
+ " BAILED=yes LayoutCommits=0"
+ "%{public, signpost.description:begin_time}llu"
+ "%{public, signpost.description:end_time}llu LayoutCommits=%{public, signpost.telemetry:number1}u enableTelemetry=YES "
+ "%{public, signpost.description:quiescent_time}llu LayoutCommits=%{public, signpost.telemetry:number1}u enableTelemetry=YES "
+ "ALMLayoutFirstQuietMs"
+ "ALMLayoutQuietMs"
+ "ApplicationLaunchExtendedInferred"
+ "ApplicationLaunchExtendedInferred bailed (dirty): capped=%d layout_commits=%u"
+ "ApplicationLaunchLayoutQuiescent"
+ "ApplicationLaunchLayoutQuiescent fired: layout_commits=%u end_mct=%llu"
+ "CATransaction"
+ "InferredExtendedLaunch"
+ "inferred_extended_launch_began"
```
