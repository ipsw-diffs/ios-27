## PassKitCore

> `/System/Library/PrivateFrameworks/PassKitCore.framework/PassKitCore`

```diff

-1696.3.6.4.0
-  __TEXT.__text: 0x927a48
-  __TEXT.__objc_methlist: 0x72d90
-  __TEXT.__const: 0x2d780
+1696.4.1.2.0
+  __TEXT.__text: 0x926ae0
+  __TEXT.__objc_methlist: 0x72de8
+  __TEXT.__const: 0x2d760
   __TEXT.__swift5_typeref: 0x8da0
-  __TEXT.__cstring: 0x7498f
+  __TEXT.__cstring: 0x74931
   __TEXT.__constg_swiftt: 0x7588
   __TEXT.__swift5_reflstr: 0x664d
   __TEXT.__swift5_fieldmd: 0x7de0

   __TEXT.__swift5_proto: 0x13f0
   __TEXT.__swift5_types: 0x7f8
   __TEXT.__swift5_capture: 0x543c
-  __TEXT.__oslogstring: 0x3cd8f
+  __TEXT.__oslogstring: 0x3cd48
   __TEXT.__swift_as_entry: 0x198
-  __TEXT.__swift_as_ret: 0x1c0
-  __TEXT.__swift_as_cont: 0x3b4
+  __TEXT.__swift_as_ret: 0x1bc
+  __TEXT.__swift_as_cont: 0x3ac
   __TEXT.__swift5_mpenum: 0x140
   __TEXT.__swift5_protos: 0x68
   __TEXT.__swift5_types2: 0x4
   __TEXT.__gcc_except_tab: 0x6bd0
   __TEXT.__ustring: 0x1e76
-  __TEXT.__unwind_info: 0x20078
-  __TEXT.__eh_frame: 0x8a08
+  __TEXT.__unwind_info: 0x20068
+  __TEXT.__eh_frame: 0x8978
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x110
   __DATA_CONST.__objc_protolist: 0x5d0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x255b8
+  __DATA_CONST.__objc_selrefs: 0x255f0
   __DATA_CONST.__objc_protorefs: 0x260
   __DATA_CONST.__objc_superrefs: 0x3160
   __DATA_CONST.__objc_arraydata: 0x2a78
   __DATA_CONST.__got: 0x53a8
   __AUTH_CONST.__const: 0x27288
   __AUTH_CONST.__cfstring: 0x7b000
-  __AUTH_CONST.__objc_const: 0xd0a98
+  __AUTH_CONST.__objc_const: 0xd0b28
   __AUTH_CONST.__objc_arrayobj: 0xd38
   __AUTH_CONST.__objc_intobj: 0x11e8
   __AUTH_CONST.__objc_dictobj: 0x1608

   __AUTH.__data: 0x59a8
   __AUTH.__thread_vars: 0x18
   __AUTH.__thread_bss: 0x8
-  __DATA.__objc_ivar: 0x7388
+  __DATA.__objc_ivar: 0x7394
   __DATA.__data: 0xa2b0
   __DATA.__bss: 0x26858
   __DATA.__common: 0xc39

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 56059
-  Symbols:   79368
-  CStrings:  21916
+  Functions: 56063
+  Symbols:   79378
+  CStrings:  21912
 
Symbols:
+ -[PKPaymentAuthorizationStateMachine ignoresHostOcclusion]
+ -[PKPaymentAuthorizationStateMachine isAwaitingMerchantSessionReply]
+ -[PKPaymentAuthorizationStateMachine isBeingReplaced]
+ -[PKPaymentAuthorizationStateMachine merchantSessionRequestOutstanding]
+ -[PKPaymentAuthorizationStateMachine setIgnoresHostOcclusion:]
+ -[PKPaymentAuthorizationStateMachine setIsBeingReplaced:]
+ -[PKPaymentAuthorizationStateMachine setMerchantSessionRequestOutstanding:]
+ GCC_except_table159
+ GCC_except_table196
+ GCC_except_table203
+ GCC_except_table212
+ GCC_except_table254
+ GCC_except_table267
+ GCC_except_table275
+ _OBJC_IVAR_$_PKPaymentAuthorizationStateMachine._ignoresHostOcclusion
+ _OBJC_IVAR_$_PKPaymentAuthorizationStateMachine._isBeingReplaced
+ _OBJC_IVAR_$_PKPaymentAuthorizationStateMachine._merchantSessionRequestOutstanding
- GCC_except_table202
- GCC_except_table205
- GCC_except_table211
- GCC_except_table220
- GCC_except_table253
- GCC_except_table263
- GCC_except_table291
CStrings:
+ "Waiting for the merchant session requested by the replaced state machine"
+ "\xe1"
- "Attachment collection failed: "
- "Failed to launch TapToRadar: "
- "RemoteDeviceSelections"
- "TapToRadar: URL generation failed: %@"
- "TapToRadar: attachment collection failed: %@"
- "TapToRadar: collected %ld attachment(s)"
```
