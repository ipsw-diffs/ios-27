## gpsd

> `/usr/libexec/gpsd`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_entry`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__oslogstring`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_protos`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-369.0.1.0.0
-  __TEXT.__text: 0x17936c
+375.0.2.0.0
+  __TEXT.__text: 0x17914c
   __TEXT.__auth_stubs: 0x20b0
   __TEXT.__objc_stubs: 0x860
   __TEXT.__init_offsets: 0x30
   __TEXT.__objc_methlist: 0x1b4
-  __TEXT.__gcc_except_tab: 0x909c
-  __TEXT.__const: 0xf3b0
+  __TEXT.__gcc_except_tab: 0x9070
+  __TEXT.__const: 0xf1b0
   __TEXT.__swift5_entry: 0x8
   __TEXT.__constg_swiftt: 0x6a4
   __TEXT.__swift5_typeref: 0x2f1

   __TEXT.__objc_classname: 0x28b
   __TEXT.__objc_methname: 0x822
   __TEXT.__swift5_capture: 0x188
-  __TEXT.__cstring: 0xa8a0
+  __TEXT.__cstring: 0xa5cc
   __TEXT.__swift5_proto: 0x10
   __TEXT.__swift5_protos: 0xc
   __TEXT.__objc_methtype: 0x16c
-  __TEXT.__unwind_info: 0x8578
+  __TEXT.__unwind_info: 0x8548
   __TEXT.__eh_frame: 0xbd8
-  __DATA_CONST.__const: 0x103d8
+  __DATA_CONST.__const: 0x10348
   __DATA_CONST.__cfstring: 0x1240
   __DATA_CONST.__objc_classlist: 0x80
   __DATA_CONST.__objc_protolist: 0x28

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 10172
-  Symbols:   15600
+  Functions: 10160
+  Symbols:   15576
   CStrings:  2572
 
Symbols:
+ /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Binaries/CoreGPS/install/Symbols/BuiltProducts/libGPSDaemon.a(GpsdClientManager-07b7a47bd6e7a6ce43d0457359a84f7e.o)
+ GCC_except_table121
+ GCC_except_table136
+ GCC_except_table263
+ GCC_except_table65
+ GCC_except_table73
+ __ZN16GnssDeviceCommon20timeTransferCallbackEN4gnss6ResultENS0_16TimeTransferDataE
+ __ZN16GnssDeviceCommon26timeTransferCallbackHelperEN4gnss6ResultENS0_16TimeTransferDataE
+ __ZN21GpsdGnssDeviceManager20timeTransferCallbackEN4gnss6ResultENS0_16TimeTransferDataE
+ __ZThn8_N21GpsdGnssDeviceManager20timeTransferCallbackEN4gnss6ResultENS0_16TimeTransferDataE
+ ____ZN21GpsdGnssDeviceManager20timeTransferCallbackEN4gnss6ResultENS0_16TimeTransferDataE_block_invoke
+ ____ZN21GpsdGnssDeviceManager21timeTransferPulseMarkEN7GnssHal21TimeTransferPulseMarkE_block_invoke
- /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Binaries/CoreGPS/install/Symbols/BuiltProducts/libGPSDaemon.a(GpsdClientManager-e713831a9cab4e7ea70a611b0bea0521.o)
- GCC_except_table117
- GCC_except_table132
- GCC_except_table242
- GCC_except_table259
- GCC_except_table59
- GCC_except_table66
- GCC_except_table72
- __ZNKSt3__110__function6__funcIZN16GnssDeviceCommon30timeTransferPulseMarkHalHelperEN7GnssHal21TimeTransferPulseMarkEE3$_0FvvEE11target_typeEv
- __ZNKSt3__110__function6__funcIZN16GnssDeviceCommon30timeTransferPulseMarkHalHelperEN7GnssHal21TimeTransferPulseMarkEE3$_0FvvEE6targetERKSt9type_info
- __ZNKSt3__110__function6__funcIZN16GnssDeviceCommon30timeTransferPulseMarkHalHelperEN7GnssHal21TimeTransferPulseMarkEE3$_0FvvEE7__cloneEPNS0_6__baseIS6_EE
- __ZNKSt3__110__function6__funcIZN16GnssDeviceCommon30timeTransferPulseMarkHalHelperEN7GnssHal21TimeTransferPulseMarkEE3$_0FvvEE7__cloneEv
- __ZNKSt3__110__function6__funcIZZN16GnssDeviceCommon26setTimeTransferPulseHelperENS_8functionIFvN4gnss6ResultEEEEENK3$_0clES5_NS4_16TimeTransferDataEEUlvE_FvvEE11target_typeEv
- __ZNKSt3__110__function6__funcIZZN16GnssDeviceCommon26setTimeTransferPulseHelperENS_8functionIFvN4gnss6ResultEEEEENK3$_0clES5_NS4_16TimeTransferDataEEUlvE_FvvEE6targetERKSt9type_info
- __ZNKSt3__110__function6__funcIZZN16GnssDeviceCommon26setTimeTransferPulseHelperENS_8functionIFvN4gnss6ResultEEEEENK3$_0clES5_NS4_16TimeTransferDataEEUlvE_FvvEE7__cloneEPNS0_6__baseISB_EE
- __ZNKSt3__110__function6__funcIZZN16GnssDeviceCommon26setTimeTransferPulseHelperENS_8functionIFvN4gnss6ResultEEEEENK3$_0clES5_NS4_16TimeTransferDataEEUlvE_FvvEE7__cloneEv
- __ZNSt3__110__function6__funcIZN16GnssDeviceCommon30timeTransferPulseMarkHalHelperEN7GnssHal21TimeTransferPulseMarkEE3$_0FvvEE18destroy_deallocateEv
- __ZNSt3__110__function6__funcIZN16GnssDeviceCommon30timeTransferPulseMarkHalHelperEN7GnssHal21TimeTransferPulseMarkEE3$_0FvvEE7destroyEv
- __ZNSt3__110__function6__funcIZN16GnssDeviceCommon30timeTransferPulseMarkHalHelperEN7GnssHal21TimeTransferPulseMarkEE3$_0FvvEED0Ev
- __ZNSt3__110__function6__funcIZN16GnssDeviceCommon30timeTransferPulseMarkHalHelperEN7GnssHal21TimeTransferPulseMarkEE3$_0FvvEED1Ev
- __ZNSt3__110__function6__funcIZN16GnssDeviceCommon30timeTransferPulseMarkHalHelperEN7GnssHal21TimeTransferPulseMarkEE3$_0FvvEEclEv
- __ZNSt3__110__function6__funcIZZN16GnssDeviceCommon26setTimeTransferPulseHelperENS_8functionIFvN4gnss6ResultEEEEENK3$_0clES5_NS4_16TimeTransferDataEEUlvE_FvvEE18destroy_deallocateEv
- __ZNSt3__110__function6__funcIZZN16GnssDeviceCommon26setTimeTransferPulseHelperENS_8functionIFvN4gnss6ResultEEEEENK3$_0clES5_NS4_16TimeTransferDataEEUlvE_FvvEE7destroyEv
- __ZNSt3__110__function6__funcIZZN16GnssDeviceCommon26setTimeTransferPulseHelperENS_8functionIFvN4gnss6ResultEEEEENK3$_0clES5_NS4_16TimeTransferDataEEUlvE_FvvEED0Ev
- __ZNSt3__110__function6__funcIZZN16GnssDeviceCommon26setTimeTransferPulseHelperENS_8functionIFvN4gnss6ResultEEEEENK3$_0clES5_NS4_16TimeTransferDataEEUlvE_FvvEED1Ev
- __ZNSt3__110__function6__funcIZZN16GnssDeviceCommon26setTimeTransferPulseHelperENS_8functionIFvN4gnss6ResultEEEEENK3$_0clES5_NS4_16TimeTransferDataEEUlvE_FvvEEclEv
- __ZTINSt3__110__function6__funcIZN16GnssDeviceCommon30timeTransferPulseMarkHalHelperEN7GnssHal21TimeTransferPulseMarkEE3$_0FvvEEE
- __ZTINSt3__110__function6__funcIZZN16GnssDeviceCommon26setTimeTransferPulseHelperENS_8functionIFvN4gnss6ResultEEEEENK3$_0clES5_NS4_16TimeTransferDataEEUlvE_FvvEEE
- __ZTIZN16GnssDeviceCommon30timeTransferPulseMarkHalHelperEN7GnssHal21TimeTransferPulseMarkEE3$_0
- __ZTIZZN16GnssDeviceCommon26setTimeTransferPulseHelperENSt3__18functionIFvN4gnss6ResultEEEEENK3$_0clES3_NS2_16TimeTransferDataEEUlvE_
- __ZTSNSt3__110__function6__funcIZN16GnssDeviceCommon30timeTransferPulseMarkHalHelperEN7GnssHal21TimeTransferPulseMarkEE3$_0FvvEEE
- __ZTSNSt3__110__function6__funcIZZN16GnssDeviceCommon26setTimeTransferPulseHelperENS_8functionIFvN4gnss6ResultEEEEENK3$_0clES5_NS4_16TimeTransferDataEEUlvE_FvvEEE
- __ZTSZN16GnssDeviceCommon30timeTransferPulseMarkHalHelperEN7GnssHal21TimeTransferPulseMarkEE3$_0
- __ZTSZZN16GnssDeviceCommon26setTimeTransferPulseHelperENSt3__18functionIFvN4gnss6ResultEEEEENK3$_0clES3_NS2_16TimeTransferDataEEUlvE_
- __ZTVNSt3__110__function6__funcIZN16GnssDeviceCommon30timeTransferPulseMarkHalHelperEN7GnssHal21TimeTransferPulseMarkEE3$_0FvvEEE
- __ZTVNSt3__110__function6__funcIZZN16GnssDeviceCommon26setTimeTransferPulseHelperENS_8functionIFvN4gnss6ResultEEEEENK3$_0clES5_NS4_16TimeTransferDataEEUlvE_FvvEEE
CStrings:
+ "#version,CoreGPS-375.0.2,machContSec,%{public}.3f,BuildTime,{Dec 11 2026,18:36:30}"
+ "/^sdk/usr/local/include/google/protobuf/repeated_field.h"
+ "18:36:28"
+ "18:39:11"
+ "Dec 11 2026"
- "#version,CoreGPS-369.0.1,machContSec,%{public}.3f,BuildTime,{Nov 17 2026,20:41:23}"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/google/protobuf/repeated_field.h"
- "20:41:21"
- "20:43:51"
- "Nov 17 2026"
```
