## com.apple.driver.ApplePPMCPMS

> `com.apple.driver.ApplePPMCPMS`

```diff

-1191.60.11.0.0
+1191.80.6.0.0
   __TEXT.__const: 0x1150
-  __TEXT.__cstring: 0xf905
-  __TEXT.__os_log: 0x3fa9
-  __TEXT_EXEC.__text: 0x54cf8
+  __TEXT.__cstring: 0xf917
+  __TEXT.__os_log: 0x404b
+  __TEXT_EXEC.__text: 0x54d70
   __TEXT_EXEC.__auth_stubs: 0x7c0
-  __DATA.__data: 0x160
+  __DATA.__data: 0x168
   __DATA.__common: 0x500
   __DATA.__bss: 0x1c0
   __DATA_CONST.__mod_init_func: 0xe0

   __DATA_CONST.__auth_ptr: 0x10
   Functions: 2185
   Symbols:   0
-  CStrings:  1866
+  CStrings:  1869
 
Functions:
~ __os_log_internal : 300 -> 232
~ __ZN18ApplePPMUserClient27batteryIntfGetImpedanceDataEP22ppmbatteryIntfAPIInReqP24ppmbatteryIntfAPIOutReq0 : 1500 -> 1516
~ __ZN35ApplePPMCPMSSystemCapabilityMonitor25readBatteryMissingFromASBEv : 448 -> 532
~ __ZN16ApplePPMIntfAPIs16getImpedanceDataEPP7OSArrayS2_PP12OSDictionary : 1184 -> 1260
~ __ZN16ApplePPMIntfAPIs10reqIntfAPIEP12OSDictionaryPS1_ : 312 -> 316
~ sub_fffffe00093c77d0 -> sub_fffffe000946bf80 : 1420 -> 1428
CStrings:
+ "%s::%s:Error: calculateRCImpedance failed for DOD %d temp %d\n\n"
+ "%s::%s:PPM: readBatteryMissingFromASB: failed to find AppleSmartBatteryPack for battery index %d\n\n"
+ "kPPMOutImpdDataR4"
+ "kPPMOutImpdDataRFreq4"
- "kPPMOutImpdDataRFreq0"
```
