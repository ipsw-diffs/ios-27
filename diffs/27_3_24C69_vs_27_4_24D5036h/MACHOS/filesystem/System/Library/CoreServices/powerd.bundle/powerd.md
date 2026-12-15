## powerd

> `/System/Library/CoreServices/powerd.bundle/powerd`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-2043.62.1.0.0
-  __TEXT.__text: 0x78e48
-  __TEXT.__auth_stubs: 0x1c10
-  __TEXT.__objc_stubs: 0x5a80
-  __TEXT.__objc_methlist: 0x2d0c
+2043.80.8.0.0
+  __TEXT.__text: 0x798c8
+  __TEXT.__auth_stubs: 0x1c30
+  __TEXT.__objc_stubs: 0x5ca0
+  __TEXT.__objc_methlist: 0x2dd4
   __TEXT.__const: 0x540
-  __TEXT.__cstring: 0x6f12
-  __TEXT.__objc_methname: 0x73b3
-  __TEXT.__oslogstring: 0xe450
+  __TEXT.__cstring: 0x6f7b
+  __TEXT.__objc_methname: 0x76dd
+  __TEXT.__oslogstring: 0xe564
   __TEXT.__objc_classname: 0x3f3
   __TEXT.__objc_methtype: 0xaa4
-  __TEXT.__gcc_except_tab: 0x518
+  __TEXT.__gcc_except_tab: 0x54c
   __TEXT.__dlopen_cstrs: 0x300
   __TEXT.__ustring: 0x10
-  __TEXT.__unwind_info: 0x16d0
-  __DATA_CONST.__const: 0x26a0
-  __DATA_CONST.__cfstring: 0x77a0
+  __TEXT.__unwind_info: 0x1708
+  __DATA_CONST.__const: 0x26f0
+  __DATA_CONST.__cfstring: 0x77e0
   __DATA_CONST.__objc_classlist: 0xe8
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_arraydata: 0x278
   __DATA_CONST.__objc_dictobj: 0x168
   __DATA_CONST.__objc_arrayobj: 0x390
-  __DATA_CONST.__auth_got: 0xe18
+  __DATA_CONST.__auth_got: 0xe28
   __DATA_CONST.__got: 0x3c0
   __DATA_CONST.__auth_ptr: 0x38
-  __DATA.__objc_const: 0x5748
-  __DATA.__objc_selrefs: 0x1c90
-  __DATA.__objc_ivar: 0x3e0
+  __DATA.__objc_const: 0x5808
+  __DATA.__objc_selrefs: 0x1d18
+  __DATA.__objc_ivar: 0x3f0
   __DATA.__objc_data: 0x910
   __DATA.__data: 0xbb4
   __DATA.__bss: 0xdd0

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libenergytrace.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 2668
-  Symbols:   577
-  CStrings:  4106
+  Functions: 2690
+  Symbols:   579
+  CStrings:  4138
 
Symbols:
+ _IOPMScheduleUserActivityLevelNotificationWithTimeout
+ _MKBGetDeviceLockState
CStrings:
+ "CSPNActivityClassifieriOS"
+ "CoreSmartPowerNap: ActivityLevel: %llu"
+ "CoreSmartPowerNap: Failed to register for UserActivityLevel updates"
+ "CoreSmartPowerNap: activity stayed non-zero for %.1fs - counting as interruption"
+ "Reported failed-auth health data (packId=%u serviceFlags=0x%llx serviceState=%d ncc=%d)"
+ "T@\"NSObject<OS_dispatch_source>\",&,N,V_activity_interruption_debounce_timer"
+ "TB,V_activity_level_inactive"
+ "TB,V_activity_level_trigger_enabled"
+ "TB,V_screen_locked"
+ "_activity_interruption_debounce_timer"
+ "_activity_level_inactive"
+ "_activity_level_trigger_enabled"
+ "_screen_locked"
+ "activityInterruptionDebounceSeconds"
+ "activity_interruption_debounce_timer"
+ "activity_level_inactive"
+ "activity_level_trigger_enabled"
+ "cancelActivityInterruptionDebounceTimer"
+ "iosActivityClassifierEnabled"
+ "isActivityLevelTriggerEnabled"
+ "isKeybagLocked"
+ "registerForUserActivityLevelNotifications"
+ "registerForUserActivityLevelNotificationsIfEnabled"
+ "scheduleActivityInterruptionDebounce"
+ "screen_locked"
+ "setActivity_interruption_debounce_timer:"
+ "setActivity_level_inactive:"
+ "setActivity_level_trigger_enabled:"
+ "setScreen_locked:"
+ "updateCombinedInactiveStateIfNeeded"
+ "updateUserActivityLevel:"
+ "v24@?0Q8Q16"
```
