## callservicesd

> `/System/Library/PrivateFrameworks/TelephonyUtilities.framework/callservicesd`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_selrefs`

```diff

-1626.300.62.2.1
-  __TEXT.__text: 0x5570b0
-  __TEXT.__auth_stubs: 0x6060
-  __TEXT.__objc_stubs: 0x3e400
-  __TEXT.__objc_methlist: 0x2a248
+1626.400.1.0.0
+  __TEXT.__text: 0x558478
+  __TEXT.__auth_stubs: 0x6070
+  __TEXT.__objc_stubs: 0x3e420
+  __TEXT.__objc_methlist: 0x2a280
   __TEXT.__objc_classname: 0x5cb2
-  __TEXT.__objc_methname: 0x72457
+  __TEXT.__objc_methname: 0x72497
   __TEXT.__cstring: 0x1cc9c
-  __TEXT.__objc_methtype: 0x13812
-  __TEXT.__const: 0x10890
-  __TEXT.__oslogstring: 0x54983
+  __TEXT.__objc_methtype: 0x13832
+  __TEXT.__const: 0x108a0
+  __TEXT.__oslogstring: 0x54bc3
   __TEXT.__gcc_except_tab: 0x274c
   __TEXT.__ustring: 0x10
-  __TEXT.__swift5_typeref: 0x9d10
+  __TEXT.__swift5_typeref: 0x9d22
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__constg_swiftt: 0x9f64
+  __TEXT.__constg_swiftt: 0x9f6c
   __TEXT.__swift5_builtin: 0x758
-  __TEXT.__swift5_reflstr: 0x9130
-  __TEXT.__swift5_fieldmd: 0x75d0
+  __TEXT.__swift5_reflstr: 0x9140
+  __TEXT.__swift5_fieldmd: 0x75e8
   __TEXT.__swift5_assocty: 0xa58
   __TEXT.__swift5_proto: 0x9b4
   __TEXT.__swift5_types: 0x718
-  __TEXT.__swift5_capture: 0x9dc4
+  __TEXT.__swift5_capture: 0x9df4
   __TEXT.__swift5_protos: 0x1cc
   __TEXT.__swift_as_entry: 0x304
   __TEXT.__swift_as_ret: 0x364
   __TEXT.__swift_as_cont: 0x6ac
   __TEXT.__swift5_mpenum: 0x24
-  __TEXT.__unwind_info: 0xf708
+  __TEXT.__unwind_info: 0xf720
   __TEXT.__eh_frame: 0xbbe8
-  __DATA_CONST.__const: 0x29758
+  __DATA_CONST.__const: 0x297d0
   __DATA_CONST.__cfstring: 0xc0c0
   __DATA_CONST.__objc_classlist: 0xd10
   __DATA_CONST.__objc_catlist: 0x148

   __DATA_CONST.__objc_intobj: 0x210
   __DATA_CONST.__objc_arraydata: 0x20
   __DATA_CONST.__objc_arrayobj: 0x48
-  __DATA_CONST.__auth_got: 0x3040
+  __DATA_CONST.__auth_got: 0x3048
   __DATA_CONST.__got: 0x2a68
   __DATA_CONST.__auth_ptr: 0x1670
-  __DATA.__objc_const: 0x412d8
+  __DATA.__objc_const: 0x41308
   __DATA.__objc_selrefs: 0x13de8
-  __DATA.__objc_ivar: 0x20cc
-  __DATA.__objc_data: 0xe8c8
-  __DATA.__data: 0x110d0
+  __DATA.__objc_ivar: 0x20d0
+  __DATA.__objc_data: 0xe8d0
+  __DATA.__data: 0x110f0
   __DATA.__bss: 0xebf0
   __DATA.__common: 0xbf0
   - /System/Library/Frameworks/AVFAudio.framework/AVFAudio

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 29630
-  Symbols:   3119
-  CStrings:  24870
+  Functions: 29646
+  Symbols:   3120
+  CStrings:  24880
 
Symbols:
+ _TUMinimumSupportedSharePlayProtocolVersion
CStrings:
+ "At least one participant in conversation %@ does not support SharePlay. Invalidating session %@"
+ "Not adding activity session, as not all participants are on the latest SharePlay version"
+ "Not enforcing shareplay version check due to server over-ride"
+ "Not relaying continuity session conversation %@"
+ "Received create simulated conversation with handles %@ video %@"
+ "Relaying continuity session conversation %@ as removed"
+ "Seeding callGroupUUID %@ from join request for call %@"
+ "TB,N,GisLocallyCreated,V_locallyCreated"
+ "Vv28@0:8@\"NSArray\"16B24"
+ "[WARN] All active participants in the call are not on minimum supported shareplay version"
+ "[WARN] One or more participant on %@ is on an older share play protocol %@ version %@"
+ "createIncomingConversationWithHandles:video:"
- "Received create simulated conversation with handles %@"
- "createIncomingConversationWithHandles:"
```
