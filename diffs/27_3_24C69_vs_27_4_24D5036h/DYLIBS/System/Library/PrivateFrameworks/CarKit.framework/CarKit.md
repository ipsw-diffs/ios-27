## CarKit

> `/System/Library/PrivateFrameworks/CarKit.framework/CarKit`

```diff

-808.9.1.0.0
-  __TEXT.__text: 0x6421c
-  __TEXT.__objc_methlist: 0x65e4
+809.2.0.0.0
+  __TEXT.__text: 0x64680
+  __TEXT.__objc_methlist: 0x6694
   __TEXT.__const: 0x568
   __TEXT.__gcc_except_tab: 0xa44
-  __TEXT.__oslogstring: 0x6e16
-  __TEXT.__cstring: 0x5cdd
+  __TEXT.__oslogstring: 0x6d86
+  __TEXT.__cstring: 0x5d4d
   __TEXT.__dlopen_cstrs: 0x15e
   __TEXT.__constg_swiftt: 0x1a0
   __TEXT.__swift5_typeref: 0x17e

   __TEXT.__swift5_builtin: 0x50
   __TEXT.__swift5_assocty: 0x30
   __TEXT.__swift5_proto: 0x10
-  __TEXT.__unwind_info: 0x1c80
+  __TEXT.__unwind_info: 0x1cb0
   __TEXT.__eh_frame: 0x80
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x20f0
+  __DATA_CONST.__const: 0x2188
   __DATA_CONST.__objc_classlist: 0x288
   __DATA_CONST.__objc_catlist: 0x20
-  __DATA_CONST.__objc_protolist: 0x170
+  __DATA_CONST.__objc_protolist: 0x178
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3880
-  __DATA_CONST.__objc_protorefs: 0x108
+  __DATA_CONST.__objc_selrefs: 0x38f8
+  __DATA_CONST.__objc_protorefs: 0x110
   __DATA_CONST.__objc_superrefs: 0x1e8
   __DATA_CONST.__objc_arraydata: 0xc0
-  __DATA_CONST.__got: 0x8b0
-  __AUTH_CONST.__const: 0x1bc0
+  __DATA_CONST.__got: 0x8b8
+  __AUTH_CONST.__const: 0x1be0
   __AUTH_CONST.__cfstring: 0x5e60
-  __AUTH_CONST.__objc_const: 0x10750
+  __AUTH_CONST.__objc_const: 0x10830
   __AUTH_CONST.__objc_intobj: 0x288
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_arrayobj: 0x30
-  __AUTH_CONST.__auth_got: 0xad0
+  __AUTH_CONST.__auth_got: 0xaa8
   __AUTH.__objc_data: 0x14a0
   __AUTH.__data: 0x188
-  __DATA.__objc_ivar: 0x758
-  __DATA.__data: 0x1190
+  __DATA.__objc_ivar: 0x768
+  __DATA.__data: 0x11f0
   __DATA.__bss: 0x740
   __DATA_DIRTY.__objc_data: 0x640
   __DATA_DIRTY.__data: 0x30

   - /System/Library/PrivateFrameworks/Celestial.framework/Celestial
   - /System/Library/PrivateFrameworks/FindMyDevice.framework/FindMyDevice
   - /System/Library/PrivateFrameworks/GeoServices.framework/GeoServices
+  - /System/Library/PrivateFrameworks/HID.framework/HID
   - /System/Library/PrivateFrameworks/IAP.framework/IAP
   - /System/Library/PrivateFrameworks/LinkServices.framework/LinkServices
   - /System/Library/PrivateFrameworks/ManagedConfiguration.framework/ManagedConfiguration

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3106
-  Symbols:   4834
-  CStrings:  1453
+  Functions: 3123
+  Symbols:   4862
+  CStrings:  1452
 
Symbols:
+ -[CARInputDevice initWithServiceClient:]
+ -[CARInputDeviceManager _serviceAdded:]
+ -[CARInputDeviceManager _touchpadForHIDService:deviceUUID:vehicleInformation:]
+ -[CARInputDeviceManager dealloc]
+ -[CARInputDeviceManager endpointInputDevices]
+ -[CARInputDeviceManager eventSystemClient]
+ -[CARInputDeviceManager observers]
+ -[CARInputDeviceManager registerObserver:]
+ -[CARInputDeviceManager setEndpointInputDevices:]
+ -[CARInputDeviceManager setEventSystemClient:]
+ -[CARInputDeviceManager setObservers:]
+ -[CARInputDeviceManager setVehicleInformation:]
+ -[CARInputDeviceManager unregisterObserver:]
+ -[CARInputDeviceManager vehicleInformation]
+ -[CARInputDeviceTouchpad initWithServiceClient:settings:delegate:]
+ GCC_except_table19
+ _OBJC_CLASS_$_HIDEventSystemClient
+ _OBJC_IVAR_$_CARInputDeviceManager._endpointInputDevices
+ _OBJC_IVAR_$_CARInputDeviceManager._eventSystemClient
+ _OBJC_IVAR_$_CARInputDeviceManager._observers
+ _OBJC_IVAR_$_CARInputDeviceManager._vehicleInformation
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CARInputDeviceManagerObserving
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CARInputDeviceManagerObserving
+ __OBJC_$_PROTOCOL_REFS_CARInputDeviceManagerObserving
+ __OBJC_LABEL_PROTOCOL_$_CARInputDeviceManagerObserving
+ __OBJC_PROTOCOL_$_CARInputDeviceManagerObserving
+ __OBJC_PROTOCOL_REFERENCE_$_CARInputDeviceManagerObserving
+ ___100-[CARInputDeviceManager _generateInputDevicesWithEndpointInputDevices:screenIDs:vehicleInformation:]_block_invoke
+ ___100-[CARInputDeviceManager _generateInputDevicesWithEndpointInputDevices:screenIDs:vehicleInformation:]_block_invoke_2
+ ___39-[CARInputDeviceManager _serviceAdded:]_block_invoke
+ ___42-[CARInputDeviceManager registerObserver:]_block_invoke
+ ___block_descriptor_32_e32_"NSDictionary"16?0"NSString"8l
+ ___block_descriptor_40_e8_32s_e26_v16?0"HIDServiceClient"8ls32l8
+ ___block_descriptor_48_e8_32s40s_e22_B16?0"NSDictionary"8ls32l8s40l8
+ ___block_descriptor_48_e8_32s40s_e26_B16?0"HIDServiceClient"8ls32l8s40l8
- -[CARInputDevice initWithServiceClient:UUID:]
- -[CARInputDeviceTouchpad initWithServiceClient:UUID:settings:delegate:]
- _IOHIDEventSystemClientCopyServices
- _IOHIDEventSystemClientCreateWithType
- _IOHIDEventSystemClientSetMatching
- _IOHIDServiceClientCopyProperty
- _IOHIDServiceClientGetRegistryID
CStrings:
+ "@\"NSDictionary\"16@?0@\"NSString\"8"
+ "B16@?0@\"HIDServiceClient\"8"
+ "B16@?0@\"NSDictionary\"8"
+ "Created touchpad: %{public}@"
+ "No matching HID service found for endpoint input device ID %{public}@"
+ "v16@?0@\"HIDServiceClient\"8"
- "\t%{public}@"
- "\t%{public}@ : %{public}@"
- "\tCreated touchpad: %{public}@"
- "CARInputDeviceManager generating input devices END"
- "CARInputDeviceManager generating input devices START"
- "Endpoint input devices:"
- "IOHIDServices for screen \"%{public}@\":"
```
