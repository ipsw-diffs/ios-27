## dasd

> `/usr/libexec/dasd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-2467.62.1.0.0
-  __TEXT.__text: 0x188188
+2467.80.12.0.0
+  __TEXT.__text: 0x18a520
   __TEXT.__auth_stubs: 0x22a0
-  __TEXT.__objc_stubs: 0x1c9e0
-  __TEXT.__objc_methlist: 0x14294
+  __TEXT.__objc_stubs: 0x1cda0
+  __TEXT.__objc_methlist: 0x14334
   __TEXT.__const: 0x15c8
-  __TEXT.__objc_methname: 0x3106d
-  __TEXT.__cstring: 0x11376
-  __TEXT.__oslogstring: 0x180f9
+  __TEXT.__objc_methname: 0x3148d
+  __TEXT.__cstring: 0x114b6
+  __TEXT.__oslogstring: 0x18119
   __TEXT.__objc_classname: 0x1e28
-  __TEXT.__objc_methtype: 0x4691
+  __TEXT.__objc_methtype: 0x4681
   __TEXT.__gcc_except_tab: 0x532c
   __TEXT.__dlopen_cstrs: 0x602
   __TEXT.__swift5_typeref: 0x966

   __TEXT.__swift_as_cont: 0x80
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_protos: 0x8
-  __TEXT.__unwind_info: 0x5498
+  __TEXT.__unwind_info: 0x5520
   __TEXT.__eh_frame: 0xbd0
-  __DATA_CONST.__const: 0x5230
-  __DATA_CONST.__cfstring: 0x12820
+  __DATA_CONST.__const: 0x5280
+  __DATA_CONST.__cfstring: 0x12a40
   __DATA_CONST.__objc_classlist: 0x750
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x248

   __DATA_CONST.__objc_protorefs: 0x70
   __DATA_CONST.__objc_superrefs: 0x600
   __DATA_CONST.__objc_intobj: 0x17e8
-  __DATA_CONST.__objc_arraydata: 0x4f8
+  __DATA_CONST.__objc_arraydata: 0x528
   __DATA_CONST.__objc_arrayobj: 0x1e0
   __DATA_CONST.__objc_dictobj: 0x230
   __DATA_CONST.__objc_doubleobj: 0x50
   __DATA_CONST.__auth_got: 0x1160
-  __DATA_CONST.__got: 0xe60
+  __DATA_CONST.__got: 0xe90
   __DATA_CONST.__auth_ptr: 0x190
   __DATA.__objc_const: 0x36688
-  __DATA.__objc_selrefs: 0xa570
+  __DATA.__objc_selrefs: 0xa660
   __DATA.__objc_ivar: 0x17cc
   __DATA.__objc_data: 0x4bd8
   __DATA.__data: 0x2410

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 8779
-  Symbols:   1027
-  CStrings:  13138
+  Functions: 8813
+  Symbols:   1033
+  CStrings:  13176
 
Symbols:
+ _BMAppInFocusIdentifier
+ _BMAppLocationActivityIdentifier
+ _BMDeviceWirelessAirplaneModeIdentifier
+ _BMDeviceWirelessCellularAvailabilityStatusIdentifier
+ _BMDeviceWirelessConnectivityContextIdentifier
+ _BMDeviceWirelessWiFiIdentifier
CStrings:
+ "/app/inFocusTransitions"
+ "/app/locationActivityEvents"
+ "/device/airplaneMode"
+ "/device/cellularAvailabilityStatus"
+ "/device/connectivityContext"
+ "/device/wifi"
+ "DuetActivitySchedulerDataCollection"
+ "LocationActivity"
+ "Unable to read %@ with use case %@: %@"
+ "airplaneModeEventForStream:eventBody:atTimestamp:"
+ "appInFocusEventForStream:eventBody:atTimestamp:"
+ "appLocationActivityEventForStream:eventBody:atTimestamp:"
+ "cellNrRSRP"
+ "cellNrSNR"
+ "cellRsrp"
+ "cellSinr"
+ "cellularAvailabilityStatusEventForStream:eventBody:atTimestamp:"
+ "connectivityContextEventForStream:eventBody:atTimestamp:"
+ "deviceRegistrationStatus"
+ "deviceType"
+ "directBiomeReadStartDateForLastWrittenDate:now:"
+ "hasCellNrRSRP"
+ "hasCellNrSNR"
+ "hasCellRsrp"
+ "hasCellSinr"
+ "hasDuration"
+ "hasLqmScorecellular"
+ "hasStarting"
+ "lqmScorecellular"
+ "mediaDuration"
+ "nowPlayingEventForStream:eventBody:atTimestamp:"
+ "previousDeviceRegistrationStatus"
+ "ratType"
+ "wifiEventForStream:eventBody:atTimestamp:"
+ "writeAirplaneModeStream:toFileHandle:withEventPredicate:"
+ "writeAppInFocusStream:toFileHandle:withEventPredicate:withBiomeReadStartDate:"
+ "writeAppLocationActivityStream:toFileHandle:withEventPredicate:withBiomeReadStartDate:"
+ "writeCellularAvailabilityStatusStream:toFileHandle:withEventPredicate:"
+ "writeConnectivityContextStream:toFileHandle:withEventPredicate:"
+ "writeWiFiStream:toFileHandle:withEventPredicate:"
- "@36@0:8@16i24d28"
- "nowPlayingEventForStream:playbackState:atTimestamp:"
```
