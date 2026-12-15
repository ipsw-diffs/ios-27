## AirPlayHalogen

> `/System/Library/Audio/Plug-Ins/HAL/AirPlayHalogen.driver/AirPlayHalogen`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-1015.8.1.0.0
-  __TEXT.__text: 0xf2c0
-  __TEXT.__auth_stubs: 0x950
-  __TEXT.__const: 0xd8
-  __TEXT.__cstring: 0x3350
-  __TEXT.__oslogstring: 0x4b
-  __TEXT.__unwind_info: 0x318
+1025.2.1.0.0
+  __TEXT.__text: 0xf714
+  __TEXT.__auth_stubs: 0x990
+  __TEXT.__const: 0xd0
+  __TEXT.__cstring: 0x3654
+  __TEXT.__oslogstring: 0xb6
+  __TEXT.__unwind_info: 0x330
   __DATA_CONST.__const: 0x7b8
   __DATA_CONST.__cfstring: 0x320
-  __DATA_CONST.__auth_got: 0x4a8
-  __DATA_CONST.__got: 0x1f0
+  __DATA_CONST.__auth_got: 0x4c8
+  __DATA_CONST.__got: 0x1f8
   __DATA.__data: 0x238
   __DATA.__bss: 0x100
+  __DATA.__common: 0x10
   - /System/Library/Frameworks/CoreAudio.framework/CoreAudio
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation
   - /System/Library/Frameworks/CoreMedia.framework/CoreMedia

   - /System/Library/PrivateFrameworks/AirPlaySupport.framework/AirPlaySupport
   - /System/Library/PrivateFrameworks/CoreUtils.framework/CoreUtils
   - /usr/lib/libSystem.B.dylib
-  Functions: 326
-  Symbols:   218
-  CStrings:  253
+  Functions: 331
+  Symbols:   223
+  CStrings:  279
 
Symbols:
+ _FigSignalErrorAt3
+ __os_log_send_and_compose_impl
+ _fig_log_call_emit_and_clean_up_after_send_and_compose
+ _fig_log_emitter_get_os_log_and_send_and_compose_flags_and_os_log_type
+ _kAPEndpointStreamProperty_IsP2PConnection
+ _os_log_type_enabled
- _FigSignalErrorAtGM
CStrings:
+ "%s%s%s signalled err=%d (%s) (%s) at %s:%d"
+ "APHALAudioControl.c"
+ "APHALAudioDevice.c"
+ "APHALAudioStream.c"
+ "APHALHandoffAudioControl.c"
+ "APHALHandoffAudioDevice.c"
+ "APHALHandoffAudioStream.c"
+ "AirPlayHALPluginFactory %s: apPlugin_InstantiateAirPlayEndpointManager: APGetEndpointManager returned [%p]"
+ "Could not allocate APHALAudioSharedState"
+ "Could not allocate APHALHandoffAudioSharedState"
+ "Could not allocate volumeContextRef"
+ "Device was unplugged"
+ "EndpointStream has NULL ID"
+ "Expecting ReadInput operation"
+ "Expecting WriteMix operation"
+ "Failed to create notification queue"
+ "NULL changeRecord"
+ "Need at least one supported PCM format from endpointStream"
+ "No AudioEngine"
+ "Unknown change action"
+ "kAudioHardwareBadDeviceError"
+ "kAudioHardwareBadObjectError"
+ "kAudioHardwareIllegalOperationError"
+ "kAudioHardwareUnsupportedOperationError"
+ "kCMBaseObjectError_AllocationFailed"
+ "kCMBaseObjectError_ParamErr"
+ "kFigEndpointStreamError_InvalidParameter"
- "%s signalled err=%d at <>:%d"
```
