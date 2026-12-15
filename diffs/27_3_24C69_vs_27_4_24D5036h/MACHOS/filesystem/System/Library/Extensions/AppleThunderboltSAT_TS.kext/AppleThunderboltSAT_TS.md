## AppleThunderboltSAT_TS

> `/System/Library/Extensions/AppleThunderboltSAT_TS.kext/AppleThunderboltSAT_TS`

### Sections with Same Size but Changed Content

- `__DATA.__data`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__mod_term_func`
- `__DATA_CONST.__const`
- `__DATA_CONST.__kalloc_type`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__got`

```diff

-125.60.2.0.0
-  __TEXT.__cstring: 0x11871
-  __TEXT.__os_log: 0x277
-  __TEXT.__const: 0xb0
-  __TEXT_EXEC.__text: 0x273f0
-  __TEXT_EXEC.__auth_stubs: 0x680
+125.80.3.0.0
+  __TEXT.__cstring: 0x11879
+  __TEXT.__os_log: 0x380
+  __TEXT.__const: 0xa0
+  __TEXT_EXEC.__text: 0x27664
+  __TEXT_EXEC.__auth_stubs: 0x6d0
   __DATA.__data: 0x7f0
   __DATA.__common: 0x2d9
-  __DATA.__bss: 0x528
+  __DATA.__bss: 0x530
   __DATA_CONST.__mod_init_func: 0x90
   __DATA_CONST.__mod_term_func: 0x90
   __DATA_CONST.__const: 0x5a00
   __DATA_CONST.__kalloc_type: 0x4c0
   __DATA_CONST.__kalloc_var: 0x320
-  __DATA_CONST.__auth_got: 0x340
+  __DATA_CONST.__auth_got: 0x368
   __DATA_CONST.__got: 0x110
   Functions: 646
-  Symbols:   1269
-  CStrings:  1067
+  Symbols:   1280
+  CStrings:  1072
 
Symbols:
+ _IOMappedRead32
+ __ZL18sNoRegAccessLogged
+ __ZL24kSATHostGTBBridgeATCBase
+ __ZL7sBridge
+ __ZL9sampleOneP31AppleThunderboltSATTimeSyncPortP27AIAThunderboltBridgeServicejjj38AppleThunderboltAIATimestampPairSourceP11IOAIAAccess
+ __ZN18AIATimeSyncHandler12initWithPortEP31AppleThunderboltSATTimeSyncPorth
+ __ZN18AIATimeSyncHandler6createEP31AppleThunderboltSATTimeSyncPorth
+ __ZN27AIAThunderboltBridgeService16getTimestampPairEjjP32AppleThunderboltAIATimestampPair38AppleThunderboltAIATimestampPairSource
+ __ZN27AIAThunderboltBridgeService22getIOAIAControllerPortEj
+ __ZN27AIAThunderboltBridgeService26LinkAndAIAToRIDTranslationEjj
+ __ZN27AIAThunderboltBridgeService9metaClassE
+ __ZN9IOService19copyMatchingServiceEP12OSDictionary
+ __ZNK15OSMetaClassBase8metaCastEPKc
+ __ZZL13noteRegAccessjbE11_os_log_fmt
+ __ZZL13readDeviceGTBP11IOAIAAccessjjPyE11_os_log_fmt
+ __ZZL13resolveBridgevE11_os_log_fmt
+ __ZZL13resolveBridgevE11_os_log_fmt_0
+ __ZZL16collectRegAccessP27AIAThunderboltBridgeServiceP17AIARegAccessByDieE11_os_log_fmt
+ __ZZL16collectRegAccessP27AIAThunderboltBridgeServiceP17AIARegAccessByDieE11_os_log_fmt_0
+ __ZZL17triggerCaptureReqP11IOAIAAccessjjE11_os_log_fmt
+ __ZZL18registerAMLHandlerP14RTBuddyServicePKchE11_os_log_fmt
+ __ZZL23registerHandlersForRolePKchE11_os_log_fmt
+ __ZZL23registerHandlersForRolePKchE11_os_log_fmt_0
+ __ZZL9sampleOneP31AppleThunderboltSATTimeSyncPortP27AIAThunderboltBridgeServicejjj38AppleThunderboltAIATimestampPairSourceP11IOAIAAccessE11_os_log_fmt
- __ZL13kAIARidTables
- __ZL17sAIARoutingOption
- __ZL9sampleOneP31AppleThunderboltSATTimeSyncPortP15IOAIAController38AppleThunderboltAIATimestampPairSourcePK14AIAAccessByDie
- __ZN15IOAIAController9metaClassE
- __ZN18AIATimeSyncHandler12initWithPortEP31AppleThunderboltSATTimeSyncPort
- __ZN18AIATimeSyncHandler6createEP31AppleThunderboltSATTimeSyncPort
- __ZN9IOService19getMatchingServicesEP12OSDictionary
- __ZZL13readDeviceGTBP11IOAIAAccessjPyE11_os_log_fmt
- __ZZL18registerAMLHandlerP14RTBuddyServicePKcE11_os_log_fmt
- __ZZL23registerHandlersForRolePKcE11_os_log_fmt
- __ZZL23registerHandlersForRolePKcE11_os_log_fmt_0
- __ZZL24triggerDeviceCaptureReqsP14AIAAccessByDiePP10OSIteratorE11_os_log_fmt
- __ZZL9sampleOneP31AppleThunderboltSATTimeSyncPortP15IOAIAController38AppleThunderboltAIATimestampPairSourcePK14AIAAccessByDieE11_os_log_fmt
Functions:
~ __ZN18AIATimeSyncHandler6createEP31AppleThunderboltSATTimeSyncPort -> __ZN18AIATimeSyncHandler6createEP31AppleThunderboltSATTimeSyncPorth : 200 -> 216
~ __ZN18AIATimeSyncHandler12initWithPortEP31AppleThunderboltSATTimeSyncPort -> __ZN18AIATimeSyncHandler12initWithPortEP31AppleThunderboltSATTimeSyncPorth : 128 -> 136
~ __ZN18AIATimeSyncHandler12processEntryEN7libkern11bounded_ptrIK10_log_entryN9os_detail21panic_trapping_policyEEEP13logSourceInfo : 320 -> 288
~ __Z15AIATimeSyncInitv : 1328 -> 1312
~ __ZL9sampleCIOPvP31AppleThunderboltSATTimeSyncPort : 928 -> 1652
~ __Z19AIATimeSyncTeardownv : 176 -> 220
~ __ZL9sampleOneP31AppleThunderboltSATTimeSyncPortP15IOAIAController38AppleThunderboltAIATimestampPairSourcePK14AIAAccessByDie -> __ZL9sampleOneP31AppleThunderboltSATTimeSyncPortP27AIAThunderboltBridgeServicejjj38AppleThunderboltAIATimestampPairSourceP11IOAIAAccess : 852 -> 736
CStrings:
+ "1.0.110"
+ "125.80.3"
+ "18:33:25"
+ "AIAThunderboltBridgeService"
+ "Dec 11 2026"
+ "InstanceID"
+ "ts_bridge - AIA bridge resolved"
+ "ts_bridge - matched service is not %s"
+ "ts_capture_req aia=%u link=%u failed: 0x%x"
+ "ts_gtb_read aia=%u link=%u failed: 0x%x"
+ "ts_regaccess %s InstanceID=%u out of range, skipping"
+ "ts_regaccess %s has no numeric InstanceID, skipping"
+ "ts_regaccess aia=%u has no published reg-access nub, device GTB unavailable"
+ "ts_sample side=%d aia=%u link=%u rid=%u failed: 0x%x"
- "1.0.108"
- "125.60.2"
- "20:32:41"
- "IOAIAController"
- "Nov 17 2026"
- "aiahostrouting"
- "ts_capture_req write to %s link=%u failed: 0x%x"
- "ts_gtb_read %s link=%u failed: 0x%x"
- "ts_sample side=%d rid=%u failed: 0x%x"
```
