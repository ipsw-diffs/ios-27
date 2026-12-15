## DaemonUtils

> `/System/Library/Frameworks/LocalAuthentication.framework/Support/DaemonUtils.framework/DaemonUtils`

```diff

-2319.60.22.0.0
-  __TEXT.__text: 0x89d4
+2319.80.15.0.0
+  __TEXT.__text: 0x8d60
   __TEXT.__objc_methlist: 0x1220
   __TEXT.__const: 0x160
-  __TEXT.__cstring: 0x52d
+  __TEXT.__cstring: 0x5a2
   __TEXT.__oslogstring: 0x96d
-  __TEXT.__gcc_except_tab: 0xd0
-  __TEXT.__unwind_info: 0x3a0
+  __TEXT.__gcc_except_tab: 0xe4
+  __TEXT.__unwind_info: 0x3b8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x1a0
+  __DATA_CONST.__const: 0x218
   __DATA_CONST.__objc_classlist: 0x68
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xae8
+  __DATA_CONST.__objc_selrefs: 0xaf8
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x58
   __DATA_CONST.__objc_arraydata: 0x30
   __DATA_CONST.__got: 0x238
   __AUTH_CONST.__const: 0x1c0
-  __AUTH_CONST.__cfstring: 0x5e0
-  __AUTH_CONST.__objc_const: 0x2b20
+  __AUTH_CONST.__cfstring: 0x620
+  __AUTH_CONST.__objc_const: 0x2b80
   __AUTH_CONST.__objc_intobj: 0xa8
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__auth_got: 0x2b8
-  __DATA.__objc_ivar: 0x164
+  __DATA.__objc_ivar: 0x170
   __DATA.__data: 0x3c0
   __DATA.__bss: 0x28
   __DATA_DIRTY.__objc_data: 0x410

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 331
-  Symbols:   743
-  CStrings:  109
+  Functions: 334
+  Symbols:   752
+  CStrings:  114
 
Symbols:
+ -[LAAnalyticsDTO _checkLocationServicesWithCompletion:]
+ -[LAAnalyticsDTO initForStatusMonitoringWithEnvironment:device:locationServicesProvider:workQueue:]
+ GCC_except_table18
+ _OBJC_IVAR_$_LAAnalyticsDTO._locationServices
+ _OBJC_IVAR_$_LAAnalyticsDTO._locationServicesEnabled
+ _OBJC_IVAR_$_LAAnalyticsDTO._significantLocationsEnabled
+ ___55-[LAAnalyticsDTO _checkLocationServicesWithCompletion:]_block_invoke
+ ___55-[LAAnalyticsDTO _checkLocationServicesWithCompletion:]_block_invoke_2
+ ___99-[LAAnalyticsDTO initForStatusMonitoringWithEnvironment:device:locationServicesProvider:workQueue:]_block_invoke
+ ___block_descriptor_48_e8_32s40bs_e30_v24?0"NSNumber"8"NSError"16ls32l8s40l8
+ ___block_descriptor_48_e8_32s40bs_e30_v24?0"NSNumber"8"NSError"16ls40l8s32l8
+ ___block_descriptor_48_e8_32s40w_e31_v24?0"NSNumber"8"NSNumber"16lw40l8s32l8
- -[LAAnalyticsDTO _checkStatusWithEnvironment:]
- -[LAAnalyticsDTO initForStatusMonitoringWithEnvironment:device:workQueue:]
- ___74-[LAAnalyticsDTO initForStatusMonitoringWithEnvironment:device:workQueue:]_block_invoke
CStrings:
+ "LocationServicesEnabled"
+ "SignificantLocationsEnabled"
+ "v24@?0@\"NSNumber\"8@\"NSError\"16"
+ "v24@?0@\"NSNumber\"8@\"NSNumber\"16"
+ "\xa1"
```
