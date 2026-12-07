## com.apple.DriverKit-AppleBCMWLAN

> `/System/Library/DriverExtensions/com.apple.DriverKit-AppleBCMWLAN.dext/com.apple.DriverKit-AppleBCMWLAN`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__cstring`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

 1585.2.0.0.0
-  __TEXT.__text: 0x292450
+  __TEXT.__text: 0x292420
   __TEXT.__auth_stubs: 0x25c0
   __TEXT.__init_offsets: 0x1bc
   __TEXT.__cstring: 0x8364f
   __TEXT.__const: 0x7f168
   __TEXT.__oslogstring: 0x1f27
-  __TEXT.__unwind_info: 0x6000
+  __TEXT.__unwind_info: 0x5ff8
   __TEXT.__eh_frame: 0x38
   __DATA_CONST.__const: 0x212e0
   __DATA_CONST.__osclassinfo: 0x388
Functions:
~ __ZN27AppleBCMWLANChipManagerPCIe21isSafeToCaptureSoCRAMEv : 60 -> 4
~ __Z41AppleBCMWLAN_isVerboseDebugLoggingAllowedv : 80 -> 84
~ __Z35AppleBCMWLAN_isSoCRAMCaptureAllowedv -> __Z36AppleBCMWLAN_isDevFusedOrCSRInternalv : 80 -> 96
~ __Z36AppleBCMWLAN_isDevFusedOrCSRInternalv -> __Z35AppleBCMWLAN_isSoCRAMCaptureAllowedv : 96 -> 84
CStrings:
+ "Nov 14 2026 16:49:59"
- "Nov 17 2026 19:05:44"
```
