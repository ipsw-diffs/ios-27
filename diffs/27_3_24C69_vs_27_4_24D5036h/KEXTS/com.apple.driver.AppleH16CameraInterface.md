## com.apple.driver.AppleH16CameraInterface

> `com.apple.driver.AppleH16CameraInterface`

```diff

-6.203.1.0.0
+6.301.0.0.0
   __TEXT.__const: 0xa1b0
-  __TEXT.__cstring: 0x1a07e
-  __TEXT.__os_log: 0x15cb0
-  __TEXT_EXEC.__text: 0x9df34
+  __TEXT.__cstring: 0x1a1cd
+  __TEXT.__os_log: 0x15dd2
+  __TEXT_EXEC.__text: 0x9e2d4
   __TEXT_EXEC.__auth_stubs: 0x10e0
   __DATA.__data: 0x2a8
   __DATA.__common: 0x4f0

   __DATA_CONST.__auth_got: 0x870
   __DATA_CONST.__got: 0x1d0
   __DATA_CONST.__auth_ptr: 0x18
-  Functions: 1822
+  Functions: 1823
   Symbols:   0
-  CStrings:  2403
+  CStrings:  2409
 
Functions:
~ __ZN13AppleH16CamIn24DisableISPClocksAndPowerEv : 1972 -> 1876
~ __ZN13AppleH16CamIn24ISP_ForgetFirmware_gatedEv : 1580 -> 2016
+ sub_fffffe0008ea8b9c
CStrings:
+ "AppleH16CamIn:%s - Force-off of never powered-on firmware returned 0x%08X\n"
+ "AppleH16CamIn:%s - Loaded firmware was never powered on, forcing ISP off\n"
+ "AppleH16CamIn:%s - PS register offset 0x%08X off after %u retries\n"
+ "AppleH16CamIn:%s - PS register offset 0x%08X still on (0x%08X), retrying\n"
+ "ISP_ForgetFirmware_gated"
+ "powerOffSecurePSReg"
```
