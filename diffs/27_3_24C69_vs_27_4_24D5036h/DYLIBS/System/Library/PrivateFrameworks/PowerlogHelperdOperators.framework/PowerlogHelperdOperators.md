## PowerlogHelperdOperators

> `/System/Library/PrivateFrameworks/PowerlogHelperdOperators.framework/PowerlogHelperdOperators`

```diff

-3486.62.1.0.0
-  __TEXT.__text: 0x1efd04
+3486.80.16.0.0
+  __TEXT.__text: 0x1f01e0
   __TEXT.__objc_methlist: 0x11648
   __TEXT.__const: 0x730
-  __TEXT.__cstring: 0x27336
-  __TEXT.__oslogstring: 0x16bd2
-  __TEXT.__gcc_except_tab: 0x25bc
+  __TEXT.__cstring: 0x273fc
+  __TEXT.__oslogstring: 0x16bf2
+  __TEXT.__gcc_except_tab: 0x25e4
   __TEXT.__ustring: 0x10
-  __TEXT.__unwind_info: 0x3da8
+  __TEXT.__unwind_info: 0x3db0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x4630
+  __DATA_CONST.__const: 0x4670
   __DATA_CONST.__objc_classlist: 0x3b8
   __DATA_CONST.__objc_nlclslist: 0x108
   __DATA_CONST.__objc_protolist: 0x70

   __DATA_CONST.__objc_arraydata: 0x165e0
   __DATA_CONST.__got: 0xf98
   __AUTH_CONST.__const: 0x1b40
-  __AUTH_CONST.__cfstring: 0x34d80
+  __AUTH_CONST.__cfstring: 0x34ea0
   __AUTH_CONST.__objc_const: 0x16fc0
   __AUTH_CONST.__weak_auth_got: 0x18
   __AUTH_CONST.__objc_intobj: 0x29d0

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 8984
-  Symbols:   12138
-  CStrings:  9264
+  Functions: 8986
+  Symbols:   12146
+  CStrings:  9274
 
Symbols:
+ _kPLBatteryAgentStringRamRedundancyComparisons
+ _kPLBatteryAgentStringRamRedundancyCorrected
+ _kPLBatteryAgentStringRamRedundancyInfo
+ _kPLBatteryAgentStringRamRedundancyLastBank
+ _kPLBatteryAgentStringRamRedundancyLastInfo
+ _kPLBatteryAgentStringRamRedundancyLastOffset
+ _kPLBatteryAgentStringRamRedundancyLastTimestamp
+ _kPLBatteryAgentStringRamRedundancyUncorrectable
Functions:
~ ___42-[PLFSEventAgent initOperatorDependancies]_block_invoke : 360 -> 356
~ +[PLBatteryAgent entryEventNoneDefinitionBatteryConfig] : 7368 -> 7784
~ -[PLBatteryAgent logEventNoneBatteryConfigWithRawData:] : 10124 -> 10400
~ ___55-[PLBatteryAgent logEventNoneBatteryConfigWithRawData:]_block_invoke : 48 -> 496
+ ___55-[PLBatteryAgent logEventNoneBatteryConfigWithRawData:]_block_invoke.4974
~ -[PLBatteryAgent logEventNoneBatteryConfigWithRawData:].cold.6 : 68 -> 60
~ -[PLBatteryAgent logEventNoneBatteryConfigWithRawData:].cold.7 : 60 -> 68
~ -[PLBatteryAgent logEventNoneBatteryConfigWithRawData:].cold.8 : 108 -> 60
+ -[PLBatteryAgent logEventNoneBatteryConfigWithRawData:].cold.9
CStrings:
+ "RamRedundancy"
+ "RamRedundancyComparisons"
+ "RamRedundancyCorrected"
+ "RamRedundancyInfo"
+ "RamRedundancyLastBank"
+ "RamRedundancyLastInfo"
+ "RamRedundancyLastOffset"
+ "RamRedundancyLastTimestamp"
+ "RamRedundancyUncorrectable"
+ "Received log files request from %d"
+ "collected RamRedundancyInfo: %@"
- "Received log files request from %d, %@"
```
