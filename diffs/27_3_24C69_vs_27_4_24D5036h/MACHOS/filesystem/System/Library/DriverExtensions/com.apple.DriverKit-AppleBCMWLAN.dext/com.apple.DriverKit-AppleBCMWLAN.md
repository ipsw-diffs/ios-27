## com.apple.DriverKit-AppleBCMWLAN

> `/System/Library/DriverExtensions/com.apple.DriverKit-AppleBCMWLAN.dext/com.apple.DriverKit-AppleBCMWLAN`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__osclassinfo`
- `__DATA.__data`

```diff

-1585.2.0.0.0
-  __TEXT.__text: 0x292420
+1587.1.0.0.0
+  __TEXT.__text: 0x2925ac
   __TEXT.__auth_stubs: 0x25c0
   __TEXT.__init_offsets: 0x1bc
-  __TEXT.__cstring: 0x8364f
+  __TEXT.__cstring: 0x83692
   __TEXT.__const: 0x7f168
   __TEXT.__oslogstring: 0x1f27
   __TEXT.__unwind_info: 0x5ff8

   - /System/DriverKit/usr/lib/libc++.dylib
   Functions: 14221
   Symbols:   10302
-  CStrings:  13149
+  CStrings:  13152
 
Functions:
~ __ZN28AppleBCMWLANBusInterfacePCIe17parseTrapMiniDumpER23apple80211_fw_trap_infoPh : 400 -> 748
~ __ZN27AppleBCMWLANChipManagerPCIe21isSafeToCaptureSoCRAMEv : 4 -> 60
~ __Z41AppleBCMWLAN_isVerboseDebugLoggingAllowedv : 84 -> 80
~ __Z36AppleBCMWLAN_isDevFusedOrCSRInternalv -> __Z35AppleBCMWLAN_isSoCRAMCaptureAllowedv : 96 -> 80
~ __Z35AppleBCMWLAN_isSoCRAMCaptureAllowedv -> __Z36AppleBCMWLAN_isDevFusedOrCSRInternalv : 84 -> 96
CStrings:
+ "\"AppleBCMWLANV3_driverkit-1587.1\""
+ "/^sdk/System/DriverKit/System/Library/PrivateFrameworks/IO80211DriverKit.framework/PrivateHeaders/IO80211Util.h"
+ "AppleBCMWLANV3_driverkit-1587.1"
+ "Dec  3 2026 18:02:54"
+ "[dk] %s@%d:Error: Trap Info TLV BACKTRACE length %d exceeds dest size %zu, truncating\n"
+ "[dk] %s@%d:Error: Trap Info TLV CPU_REGS length %d exceeds dest size %zu, truncating\n"
+ "[dk] %s@%d:Error: Trap Info TLV TRAPTYPE length %d exceeds dest size %zu, truncating\n"
- "\"AppleBCMWLANV3_driverkit-1585.2\""
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/DriverKit.platform/Developer/SDKs/DriverKit.iPhoneOS27.3.Internal.sdk/System/DriverKit/System/Library/PrivateFrameworks/IO80211DriverKit.framework/PrivateHeaders/IO80211Util.h"
- "AppleBCMWLANV3_driverkit-1585.2"
- "Nov 14 2026 16:49:59"
```
