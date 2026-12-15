## AVCHalogen

> `/System/Library/Audio/Plug-Ins/AVC/AVCHalogen.driver/AVCHalogen`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-1015.8.1.0.0
-  __TEXT.__text: 0xb554
+1025.2.1.0.0
+  __TEXT.__text: 0xb70c
   __TEXT.__auth_stubs: 0x8e0
-  __TEXT.__cstring: 0x2a28
-  __TEXT.__const: 0xb8
+  __TEXT.__cstring: 0x2c56
+  __TEXT.__const: 0xb0
   __TEXT.__oslogstring: 0x4b
   __TEXT.__unwind_info: 0x248
   __DATA_CONST.__const: 0x3e8
   __DATA_CONST.__cfstring: 0x2a0
   __DATA_CONST.__auth_got: 0x470
-  __DATA_CONST.__got: 0x1f0
+  __DATA_CONST.__got: 0x1f8
   __DATA.__data: 0x1c0
   __DATA.__bss: 0x90
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /System/Library/PrivateFrameworks/AirPlaySupport.framework/AirPlaySupport
   - /System/Library/PrivateFrameworks/CoreUtils.framework/CoreUtils
   - /usr/lib/libSystem.B.dylib
-  Functions: 229
-  Symbols:   211
-  CStrings:  213
+  Functions: 232
+  Symbols:   212
+  CStrings:  232
 
Symbols:
+ _FigSignalErrorAt3
+ _kAPEndpointStreamProperty_IsP2PConnection
- _FigSignalErrorAtGM
CStrings:
+ "%s%s%s signalled err=%d (%s) (%s) at %s:%d"
+ "APHALAudioControl.c"
+ "APHALAudioDevice.c"
+ "APHALAudioStream.c"
+ "Could not allocate APHALAudioSharedState"
+ "Could not allocate volumeContextRef"
+ "Device was unplugged"
+ "EndpointStream has NULL ID"
+ "Expecting ReadInput operation"
+ "Expecting WriteMix operation"
+ "Failed to create notification queue"
+ "NULL changeRecord"
+ "No AudioEngine"
+ "Unknown change action"
+ "kAudioHardwareBadDeviceError"
+ "kAudioHardwareBadObjectError"
+ "kAudioHardwareIllegalOperationError"
+ "kAudioHardwareUnsupportedOperationError"
+ "kCMBaseObjectError_AllocationFailed"
+ "kFigEndpointStreamError_InvalidParameter"
- "%s signalled err=%d at <>:%d"
```
