## DiagnosticExtensionsDaemon

> `/System/Library/PrivateFrameworks/DiagnosticExtensionsDaemon.framework/DiagnosticExtensionsDaemon`

```diff

-225.0.0.0.0
-  __TEXT.__text: 0x75ff0
-  __TEXT.__objc_methlist: 0x7044
-  __TEXT.__const: 0x372
-  __TEXT.__cstring: 0x56f0
-  __TEXT.__gcc_except_tab: 0x1ac0
-  __TEXT.__oslogstring: 0x98c8
+225.0.1.0.0
+  __TEXT.__text: 0x76480
+  __TEXT.__objc_methlist: 0x708c
+  __TEXT.__const: 0x382
+  __TEXT.__cstring: 0x5730
+  __TEXT.__gcc_except_tab: 0x1ae4
+  __TEXT.__oslogstring: 0x9998
   __TEXT.__ustring: 0xc
   __TEXT.__constg_swiftt: 0x8c
   __TEXT.__swift5_typeref: 0x48

   __TEXT.__swift5_reflstr: 0x80
   __TEXT.__swift5_proto: 0x4
   __TEXT.__swift5_types: 0xc
-  __TEXT.__unwind_info: 0x1cd8
+  __TEXT.__unwind_info: 0x1ce8
   __TEXT.__eh_frame: 0x48
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x21b0
+  __DATA_CONST.__const: 0x21c8
   __DATA_CONST.__objc_classlist: 0x270
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0xe0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3bc0
+  __DATA_CONST.__objc_selrefs: 0x3bf8
   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x1b0
   __DATA_CONST.__objc_arraydata: 0x48
-  __DATA_CONST.__got: 0x6d8
+  __DATA_CONST.__got: 0x6e0
   __AUTH_CONST.__const: 0xc40
-  __AUTH_CONST.__cfstring: 0x5040
-  __AUTH_CONST.__objc_const: 0x13ad0
+  __AUTH_CONST.__cfstring: 0x50a0
+  __AUTH_CONST.__objc_const: 0x13b30
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_intobj: 0x360
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH_CONST.__auth_got: 0x6a0
+  __AUTH_CONST.__auth_got: 0x6b0
   __AUTH.__objc_data: 0x90
   __AUTH.__data: 0x90
-  __DATA.__objc_ivar: 0x5f8
+  __DATA.__objc_ivar: 0x600
   __DATA.__data: 0xad0
   __DATA.__bss: 0x1f0
   __DATA_DIRTY.__objc_data: 0x1890

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 2934
-  Symbols:   4300
-  CStrings:  1789
+  Functions: 2943
+  Symbols:   4316
+  CStrings:  1795
 
Symbols:
+ -[DEDBugSessionConfiguration attributesDataUsageToFeedbackAssistant]
+ -[DEDBugSessionConfiguration setAttributesDataUsageToFeedbackAssistant:]
+ -[DEDController _applyDataUsageAttributionToConfiguration:fromInbound:]
+ -[DEDXPCConnector _signingIdentifierForConnection:]
+ -[DEDXPCInbound isFeedbackAssistantCaller]
+ -[DEDXPCInbound setIsFeedbackAssistantCaller:]
+ GCC_except_table107
+ GCC_except_table135
+ GCC_except_table137
+ GCC_except_table22
+ GCC_except_table25
+ _DEDDeviceNameForProductType
+ _DEDDevicePlatformHomeView
+ _DEDFBABundleIdentifier
+ _DEDKeyAttributesDataUsageToFeedbackAssistant
+ _OBJC_IVAR_$_DEDBugSessionConfiguration._attributesDataUsageToFeedbackAssistant
+ _OBJC_IVAR_$_DEDXPCInbound._isFeedbackAssistantCaller
+ _SecTaskCopySigningIdentifier
+ _SecTaskCreateWithAuditToken
+ _kCFAllocatorDefault
- GCC_except_table106
- GCC_except_table124
- GCC_except_table134
- GCC_except_table136
CStrings:
+ "1"
+ "Could not copy signing identifier for pid [%{public}d]: [%{public}@]"
+ "Could not create task for pid [%{public}d]"
+ "Data usage attribution: finishing move [%{public}s] -> [%{public}@]"
+ "HomeView"
+ "Session [%{public}@] attributes data usage to Feedback Assistant: [%{public}d]"
+ "attributesDataUsageToFeedbackAssistant"
- "Bundle identifier responsible data usage: [%@]"
```
