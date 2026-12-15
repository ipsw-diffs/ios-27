## SymptomEvaluator

> `/System/Library/PrivateFrameworks/Symptoms.framework/Frameworks/SymptomEvaluator.framework/SymptomEvaluator`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

-2394.60.12.0.0
-  __TEXT.__text: 0x2a6c84
-  __TEXT.__objc_methlist: 0x19050
+2394.80.2.0.0
+  __TEXT.__text: 0x2a70b4
+  __TEXT.__objc_methlist: 0x19080
   __TEXT.__cstring: 0x27db0
   __TEXT.__const: 0x1308
-  __TEXT.__oslogstring: 0x484c5
+  __TEXT.__oslogstring: 0x48535
   __TEXT.__gcc_except_tab: 0x543c
   __TEXT.__dlopen_cstrs: 0x56
   __TEXT.__swift5_typeref: 0x38d

   __TEXT.bb_MAV_clp: 0x89e0
   __TEXT.bb_INT_clp: 0x6d20
   __TEXT.modules_clp: 0x16e0
-  __TEXT.__unwind_info: 0x7c28
+  __TEXT.__unwind_info: 0x7c30
   __TEXT.__eh_frame: 0x7d8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_protolist: 0x1c0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
-  __DATA_CONST.__objc_selrefs: 0xd7e0
+  __DATA_CONST.__objc_selrefs: 0xd800
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x5f0
   __DATA_CONST.__objc_arraydata: 0x980
   __DATA_CONST.__got: 0x10f0
   __AUTH_CONST.__const: 0x3250
   __AUTH_CONST.__cfstring: 0x1fd80
-  __AUTH_CONST.__objc_const: 0x42828
+  __AUTH_CONST.__objc_const: 0x42848
   __AUTH_CONST.__weak_auth_got: 0x10
   __AUTH_CONST.__objc_arrayobj: 0x1c8
   __AUTH_CONST.__objc_dictobj: 0xa00

   __AUTH_CONST.__auth_got: 0x17d0
   __AUTH.__objc_data: 0xfe8
   __AUTH.__data: 0xc8
-  __DATA.__objc_ivar: 0x3218
+  __DATA.__objc_ivar: 0x321c
   __DATA.__data: 0x1f30
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0xec8

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 12355
-  Symbols:   20209
-  CStrings:  12305
+  Functions: 12360
+  Symbols:   20216
+  CStrings:  12307
 
Symbols:
+ -[NetworkAnalyticsEngine _elevateWiFiLoadedLqmOnFreshL2Evidence]
+ -[NetworkAnalyticsEngine _forgetWiFiL2Averages]
+ -[NetworkAnalyticsEngine _restoreElevatedWiFiLoadedLqm]
+ -[NetworkAnalyticsEngine _setRealTimeLqm:onInterfaceType:]
+ GCC_except_table173
+ GCC_except_table226
+ GCC_except_table279
+ GCC_except_table285
+ GCC_except_table290
+ GCC_except_table291
+ GCC_except_table299
+ GCC_except_table327
+ GCC_except_table329
+ GCC_except_table330
+ GCC_except_table337
+ GCC_except_table338
+ GCC_except_table385
+ GCC_except_table424
+ GCC_except_table441
+ GCC_except_table452
+ GCC_except_table89
+ _OBJC_IVAR_$_NetworkAnalyticsEngine.wifiL2ElevationRetried
+ ___61-[NetworkAnalyticsEngine wifiShim_L2NewMetrics:forInterface:]_block_invoke_3
+ ___block_descriptor_80_e8_32s40r48r_e5_v8?0ls32l8r40l8r48l8
- GCC_except_table170
- GCC_except_table223
- GCC_except_table281
- GCC_except_table282
- GCC_except_table287
- GCC_except_table292
- GCC_except_table294
- GCC_except_table325
- GCC_except_table333
- GCC_except_table380
- GCC_except_table419
- GCC_except_table436
- GCC_except_table447
- GCC_except_table69
- GCC_except_table76
- GCC_except_table86
- ___block_descriptor_64_e8_32s_e5_v8?0ls32l8
CStrings:
+ "Not restoring Wi-Fi loaded LQM: no epoch"
+ "Not retrying Wi-Fi loaded LQM elevation: driver LQM %d, loaded LQM %d"
```
