## SPOwner

> `/System/Library/PrivateFrameworks/SPOwner.framework/SPOwner`

```diff

 449.32.9.13.10
-  __TEXT.__text: 0x78f18
-  __TEXT.__objc_methlist: 0xbd54
+  __TEXT.__text: 0x79b78
+  __TEXT.__objc_methlist: 0xbfdc
   __TEXT.__const: 0x608
-  __TEXT.__gcc_except_tab: 0x15a0
-  __TEXT.__cstring: 0x6ca9
+  __TEXT.__gcc_except_tab: 0x15b4
+  __TEXT.__cstring: 0x6d79
   __TEXT.__oslogstring: 0x81d8
   __TEXT.__dlopen_cstrs: 0x5a
   __TEXT.__constg_swiftt: 0x168

   __TEXT.__swift_as_entry: 0x1c
   __TEXT.__swift_as_ret: 0x18
   __TEXT.__swift_as_cont: 0x8
-  __TEXT.__unwind_info: 0x27c0
+  __TEXT.__unwind_info: 0x27f0
   __TEXT.__eh_frame: 0x330
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x21e0
-  __DATA_CONST.__objc_classlist: 0x458
+  __DATA_CONST.__const: 0x2208
+  __DATA_CONST.__objc_classlist: 0x468
   __DATA_CONST.__objc_protolist: 0x1c8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3e80
+  __DATA_CONST.__objc_selrefs: 0x3f48
   __DATA_CONST.__objc_protorefs: 0xc8
   __DATA_CONST.__objc_superrefs: 0x388
   __DATA_CONST.__objc_arraydata: 0x18
-  __DATA_CONST.__got: 0x608
+  __DATA_CONST.__got: 0x618
   __AUTH_CONST.__const: 0xbf8
-  __AUTH_CONST.__cfstring: 0x6020
-  __AUTH_CONST.__objc_const: 0x145e0
+  __AUTH_CONST.__cfstring: 0x61a0
+  __AUTH_CONST.__objc_const: 0x14b30
   __AUTH_CONST.__objc_intobj: 0xa8
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__auth_got: 0x698
-  __AUTH.__objc_data: 0xe8
-  __DATA.__objc_ivar: 0xf34
+  __AUTH.__objc_data: 0x188
+  __DATA.__objc_ivar: 0xf80
   __DATA.__data: 0x15c8
   __DATA.__bss: 0x880
   __DATA.__common: 0x20

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 4454
-  Symbols:   7410
-  CStrings:  1606
+  Functions: 4504
+  Symbols:   7503
+  CStrings:  1618
 
Symbols:
+ +[SPAccessoryHardwareFault supportsSecureCoding]
+ +[SPAccessoryHardwareFaultTemplate supportsSecureCoding]
+ -[SPAccessoryHardwareFault .cxx_destruct]
+ -[SPAccessoryHardwareFault copyWithZone:]
+ -[SPAccessoryHardwareFault encodeWithCoder:]
+ -[SPAccessoryHardwareFault faultIdentifier]
+ -[SPAccessoryHardwareFault faultType]
+ -[SPAccessoryHardwareFault initWithCoder:]
+ -[SPAccessoryHardwareFault isFatal]
+ -[SPAccessoryHardwareFault partName]
+ -[SPAccessoryHardwareFault setFaultIdentifier:]
+ -[SPAccessoryHardwareFault setFaultType:]
+ -[SPAccessoryHardwareFault setIsFatal:]
+ -[SPAccessoryHardwareFault setPartName:]
+ -[SPAccessoryHardwareFaultTemplate .cxx_destruct]
+ -[SPAccessoryHardwareFaultTemplate copyWithZone:]
+ -[SPAccessoryHardwareFaultTemplate detailedSubtitle]
+ -[SPAccessoryHardwareFaultTemplate encodeWithCoder:]
+ -[SPAccessoryHardwareFaultTemplate faults]
+ -[SPAccessoryHardwareFaultTemplate initWithCoder:]
+ -[SPAccessoryHardwareFaultTemplate setDetailedSubtitle:]
+ -[SPAccessoryHardwareFaultTemplate setFaults:]
+ -[SPAccessoryHardwareFaultTemplate setSubtitle:]
+ -[SPAccessoryHardwareFaultTemplate setTitle:]
+ -[SPAccessoryHardwareFaultTemplate subtitle]
+ -[SPAccessoryHardwareFaultTemplate title]
+ -[SPApplicationBeacon hardwareFaultDetailedSubtitle]
+ -[SPApplicationBeacon hardwareFaultState2]
+ -[SPApplicationBeacon hardwareFaultStatus]
+ -[SPApplicationBeacon hardwareFaultSubtitle]
+ -[SPApplicationBeacon hardwareFaultTitle]
+ -[SPApplicationBeacon setHardwareFaultDetailedSubtitle:]
+ -[SPApplicationBeacon setHardwareFaultState2:]
+ -[SPApplicationBeacon setHardwareFaultStatus:]
+ -[SPApplicationBeacon setHardwareFaultSubtitle:]
+ -[SPApplicationBeacon setHardwareFaultTitle:]
+ -[SPDiscoveredAccessoryProductInformation hardwareFaultTemplate]
+ -[SPDiscoveredAccessoryProductInformation setHardwareFaultTemplate:]
+ -[SPInternalSimpleBeacon hardwareFaultDetailedSubtitle]
+ -[SPInternalSimpleBeacon hardwareFaultState2]
+ -[SPInternalSimpleBeacon hardwareFaultStatus]
+ -[SPInternalSimpleBeacon hardwareFaultSubtitle]
+ -[SPInternalSimpleBeacon hardwareFaultTitle]
+ -[SPInternalSimpleBeacon setHardwareFaultDetailedSubtitle:]
+ -[SPInternalSimpleBeacon setHardwareFaultState2:]
+ -[SPInternalSimpleBeacon setHardwareFaultStatus:]
+ -[SPInternalSimpleBeacon setHardwareFaultSubtitle:]
+ -[SPInternalSimpleBeacon setHardwareFaultTitle:]
+ -[SPOwnerSession simulateHardwareFault:onBeacon:state2:completion:]
+ GCC_except_table116
+ GCC_except_table148
+ GCC_except_table152
+ GCC_except_table158
+ GCC_except_table159
+ GCC_except_table165
+ GCC_except_table168
+ GCC_except_table171
+ GCC_except_table174
+ GCC_except_table177
+ GCC_except_table182
+ GCC_except_table195
+ GCC_except_table200
+ GCC_except_table205
+ GCC_except_table210
+ GCC_except_table75
+ GCC_except_table96
+ GCC_except_table99
+ _OBJC_CLASS_$_SPAccessoryHardwareFault
+ _OBJC_CLASS_$_SPAccessoryHardwareFaultTemplate
+ _OBJC_IVAR_$_SPAccessoryHardwareFault._faultIdentifier
+ _OBJC_IVAR_$_SPAccessoryHardwareFault._faultType
+ _OBJC_IVAR_$_SPAccessoryHardwareFault._isFatal
+ _OBJC_IVAR_$_SPAccessoryHardwareFault._partName
+ _OBJC_IVAR_$_SPAccessoryHardwareFaultTemplate._detailedSubtitle
+ _OBJC_IVAR_$_SPAccessoryHardwareFaultTemplate._faults
+ _OBJC_IVAR_$_SPAccessoryHardwareFaultTemplate._subtitle
+ _OBJC_IVAR_$_SPAccessoryHardwareFaultTemplate._title
+ _OBJC_IVAR_$_SPApplicationBeacon._hardwareFaultDetailedSubtitle
+ _OBJC_IVAR_$_SPApplicationBeacon._hardwareFaultState2
+ _OBJC_IVAR_$_SPApplicationBeacon._hardwareFaultStatus
+ _OBJC_IVAR_$_SPApplicationBeacon._hardwareFaultSubtitle
+ _OBJC_IVAR_$_SPApplicationBeacon._hardwareFaultTitle
+ _OBJC_IVAR_$_SPDiscoveredAccessoryProductInformation._hardwareFaultTemplate
+ _OBJC_IVAR_$_SPInternalSimpleBeacon._hardwareFaultDetailedSubtitle
+ _OBJC_IVAR_$_SPInternalSimpleBeacon._hardwareFaultState2
+ _OBJC_IVAR_$_SPInternalSimpleBeacon._hardwareFaultStatus
+ _OBJC_IVAR_$_SPInternalSimpleBeacon._hardwareFaultSubtitle
+ _OBJC_IVAR_$_SPInternalSimpleBeacon._hardwareFaultTitle
+ _OBJC_METACLASS_$_SPAccessoryHardwareFault
+ _OBJC_METACLASS_$_SPAccessoryHardwareFaultTemplate
+ __OBJC_$_CLASS_METHODS_SPAccessoryHardwareFault
+ __OBJC_$_CLASS_METHODS_SPAccessoryHardwareFaultTemplate
+ __OBJC_$_CLASS_PROP_LIST_SPAccessoryHardwareFault
+ __OBJC_$_CLASS_PROP_LIST_SPAccessoryHardwareFaultTemplate
+ __OBJC_$_INSTANCE_METHODS_SPAccessoryHardwareFault
+ __OBJC_$_INSTANCE_METHODS_SPAccessoryHardwareFaultTemplate
+ __OBJC_$_INSTANCE_VARIABLES_SPAccessoryHardwareFault
+ __OBJC_$_INSTANCE_VARIABLES_SPAccessoryHardwareFaultTemplate
+ __OBJC_$_PROP_LIST_SPAccessoryHardwareFault
+ __OBJC_$_PROP_LIST_SPAccessoryHardwareFaultTemplate
+ __OBJC_CLASS_PROTOCOLS_$_SPAccessoryHardwareFault
+ __OBJC_CLASS_PROTOCOLS_$_SPAccessoryHardwareFaultTemplate
+ __OBJC_CLASS_RO_$_SPAccessoryHardwareFault
+ __OBJC_CLASS_RO_$_SPAccessoryHardwareFaultTemplate
+ __OBJC_METACLASS_RO_$_SPAccessoryHardwareFault
+ __OBJC_METACLASS_RO_$_SPAccessoryHardwareFaultTemplate
+ ___67-[SPOwnerSession simulateHardwareFault:onBeacon:state2:completion:]_block_invoke
+ ___block_descriptor_61_e8_32s40bs48w_e5_v8?0lw48l8s32l8s40l8
- GCC_except_table146
- GCC_except_table150
- GCC_except_table154
- GCC_except_table157
- GCC_except_table161
- GCC_except_table166
- GCC_except_table169
- GCC_except_table172
- GCC_except_table175
- GCC_except_table178
- GCC_except_table193
- GCC_except_table198
- GCC_except_table203
- GCC_except_table208
- GCC_except_table94
CStrings:
+ "+:"
+ "detailedSubtitle"
+ "faultIdentifier"
+ "faultType"
+ "faults"
+ "hardwareFaultDetailedSubtitle"
+ "hardwareFaultState2"
+ "hardwareFaultStatus"
+ "hardwareFaultSubtitle"
+ "hardwareFaultTemplate"
+ "hardwareFaultTitle"
+ "isFatal"
+ "subtitle"
- "+9"
```
