## HangTracer

> `/System/Library/PrivateFrameworks/HangTracer.framework/HangTracer`

```diff

-430.1.0.0.0
-  __TEXT.__text: 0x18828
+430.2.0.0.0
+  __TEXT.__text: 0x18e0c
   __TEXT.__lazy_helpers: 0x54
-  __TEXT.__objc_methlist: 0xb74
-  __TEXT.__const: 0x298
+  __TEXT.__objc_methlist: 0xb84
+  __TEXT.__const: 0x268
   __TEXT.__gcc_except_tab: 0x214
-  __TEXT.__cstring: 0x46a7
-  __TEXT.__oslogstring: 0x2de8
+  __TEXT.__cstring: 0x46f3
+  __TEXT.__oslogstring: 0x2ed8
   __TEXT.__ustring: 0xe0
-  __TEXT.__unwind_info: 0x620
+  __TEXT.__unwind_info: 0x638
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x18a0
+  __DATA_CONST.__const: 0x18e0
   __DATA_CONST.__objc_classlist: 0x30
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xb48
+  __DATA_CONST.__objc_selrefs: 0xb50
   __DATA_CONST.__objc_superrefs: 0x20
   __DATA_CONST.__got: 0x1f8
-  __AUTH_CONST.__const: 0x5a0
-  __AUTH_CONST.__cfstring: 0x5d40
-  __AUTH_CONST.__objc_const: 0x1cb8
+  __AUTH_CONST.__const: 0x5c0
+  __AUTH_CONST.__cfstring: 0x5d80
+  __AUTH_CONST.__objc_const: 0x1ce8
   __AUTH_CONST.__lazy_load_got: 0x8
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__auth_got: 0x628
   __AUTH.__objc_data: 0x118
-  __DATA.__objc_ivar: 0x1f4
+  __DATA.__objc_ivar: 0x1f8
   __DATA.__data: 0x310
   __DATA.__common: 0x18
-  __DATA.__bss: 0x100
+  __DATA.__bss: 0x110
   __DATA_DIRTY.__objc_data: 0xc8
   __DATA_DIRTY.__bss: 0x138
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libapp_launch_measurement.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 611
-  Symbols:   1377
-  CStrings:  1015
+  Functions: 620
+  Symbols:   1390
+  CStrings:  1021
 
Symbols:
+ -[HTPrefs samplingPercentForSubHangs]
+ _HTCreateAnalyticsEventForAlwaysOnSubHang
+ _OBJC_IVAR_$_HTPrefs._samplingPercentForSubHangs
+ ___HTCreateAnalyticsEventForAlwaysOnSubHang_block_invoke
+ ___HTCreateAnalyticsEventForAlwaysOnSubHang_block_invoke_2
+ ___alwaysOnSubHangSignpost_block_invoke
+ ___block_descriptor_48_e8_32s_e19_"NSDictionary"8?0ls32l8
+ _alwaysOnSubHangSignpost
+ _alwaysOnSubHangSignpost.onceToken
+ _alwaysOnSubHangSignpost.signpostLog
+ _kHTPrefsSamplingPercentForSubHangs
+ _kHTSubHangRunloopHang
+ _signpostSubHangInterval
CStrings:
+ "%{public, signpost.description:begin_time}llu, %{public, signpost.description:end_time}llu, BundleIdOverride=%{public, signpost.description:attribute}@ type=%{public}@"
+ "Failed to create NSString for SubHang from bundleID: %s"
+ "HangTracerSamplingPercentForSubHangs"
+ "SubHang Runloop Hang"
+ "SubHangInterval"
+ "always_on_subhang"
+ "\xf0\xf0a!f!"
- "\xf0\xf0Q!f!"
```
