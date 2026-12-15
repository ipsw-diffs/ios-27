## TCC

> `/System/Library/PrivateFrameworks/TCC.framework/TCC`

```diff

-925.0.12.0.2
-  __TEXT.__text: 0x182c8
+926.0.2.0.0
+  __TEXT.__text: 0x188d0
   __TEXT.__objc_methlist: 0x11c
-  __TEXT.__cstring: 0x38db
-  __TEXT.__oslogstring: 0x1942
+  __TEXT.__cstring: 0x39a3
+  __TEXT.__oslogstring: 0x1a27
   __TEXT.__const: 0x3a8
-  __TEXT.__unwind_info: 0x688
+  __TEXT.__unwind_info: 0x690
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x1a38
+  __DATA_CONST.__const: 0x1a58
   __DATA_CONST.__objc_classlist: 0x70
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_superrefs: 0x8
   __DATA_CONST.__got: 0x0
   __AUTH_CONST.__const: 0x348
-  __AUTH_CONST.__cfstring: 0x17e0
+  __AUTH_CONST.__cfstring: 0x1800
   __AUTH_CONST.__objc_const: 0xf58
   __AUTH_CONST.__auth_got: 0x0
   __AUTH.__objc_data: 0x190
   __AUTH.__data: 0x208
-  __DATA.__data: 0x970
-  __DATA.__bss: 0x80
+  __DATA.__data: 0x978
+  __DATA.__bss: 0x90
   __DATA_DIRTY.__objc_data: 0x2d0
   __DATA_DIRTY.__bss: 0x90
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 653
-  Symbols:   1010
-  CStrings:  665
+  Functions: 661
+  Symbols:   1020
+  CStrings:  673
 
Symbols:
+ _CFDictionaryApplyFunction
+ ___tcc_authorization_notify_live_activity_of_access_block_invoke
+ __tcc_live_activity_find_oldest
+ _clock_gettime_nsec_np
+ _kTCCAccessCheckOptionNotifyLiveActivity
+ _live_activity_lock
+ _live_activity_reported_at
+ _tcc_authorization_notify_live_activity_of_access
+ _tcc_message_options_get_notify_live_activity
+ _tcc_message_options_set_notify_live_activity
CStrings:
+ "%{public}s: %{public}@ for subject pid %d"
+ "%{public}s: %{public}@ for subject pid %d, target pid %d"
+ "%{public}s: the indirect object for %{public}@ is not a target app named by an audit token"
+ "%{public}s: unknown service %{public}@"
+ "TCCD_MSG_MESSAGE_OPTION_NOTIFY_LIVE_ACTIVITY_KEY"
+ "kTCCAccessCheckOptionNotifyLiveActivity"
+ "tcc_authorization_notify_live_activity_of_access"
+ "tcc_authorization_notify_live_activity_of_access_block_invoke"
```
