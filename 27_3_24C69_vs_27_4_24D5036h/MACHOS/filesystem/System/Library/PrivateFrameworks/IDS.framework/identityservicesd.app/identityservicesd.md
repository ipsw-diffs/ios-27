## identityservicesd

> `/System/Library/PrivateFrameworks/IDS.framework/identityservicesd.app/identityservicesd`

### Sections with Same Size but Changed Content

- `__TEXT.__swift5_capture`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_acfuncs`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__auth_ptr`

```diff

-2003.300.71.0.0
-  __TEXT.__text: 0xb09a1c
-  __TEXT.__auth_stubs: 0x7ac0
-  __TEXT.__objc_stubs: 0x4c1a0
-  __TEXT.__objc_methlist: 0x2d534
-  __TEXT.__const: 0x6fab8
-  __TEXT.__gcc_except_tab: 0x25144
-  __TEXT.__objc_methname: 0x7f775
-  __TEXT.__cstring: 0x5c679
-  __TEXT.__oslogstring: 0x8d6e3
+2003.400.1.0.0
+  __TEXT.__text: 0xb0bf54
+  __TEXT.__auth_stubs: 0x7ad0
+  __TEXT.__objc_stubs: 0x4c200
+  __TEXT.__objc_methlist: 0x2d564
+  __TEXT.__const: 0x6fb68
+  __TEXT.__gcc_except_tab: 0x251c8
+  __TEXT.__objc_methname: 0x7f815
+  __TEXT.__cstring: 0x5c7f9
+  __TEXT.__oslogstring: 0x8d873
   __TEXT.__objc_classname: 0x8d78
-  __TEXT.__objc_methtype: 0x147c9
+  __TEXT.__objc_methtype: 0x147b9
   __TEXT.__dlopen_cstrs: 0x148
   __TEXT.__ustring: 0xca0
-  __TEXT.__swift5_typeref: 0xa80c
+  __TEXT.__swift5_typeref: 0xa846
   __TEXT.__swift5_capture: 0x23cc
-  __TEXT.__constg_swiftt: 0x88a8
-  __TEXT.__swift5_reflstr: 0x9cbf
-  __TEXT.__swift5_fieldmd: 0xa4a0
-  __TEXT.__swift5_assocty: 0x1af8
+  __TEXT.__constg_swiftt: 0x88e0
+  __TEXT.__swift5_reflstr: 0x9d1f
+  __TEXT.__swift5_fieldmd: 0xa4b8
+  __TEXT.__swift5_assocty: 0x1b10
   __TEXT.__swift5_protos: 0xbc
-  __TEXT.__swift5_proto: 0x1088
-  __TEXT.__swift5_types: 0x9e4
+  __TEXT.__swift5_proto: 0x1090
+  __TEXT.__swift5_types: 0x9e8
   __TEXT.__swift_as_entry: 0x380
   __TEXT.__swift_as_ret: 0x3a8
   __TEXT.__swift_as_cont: 0x5b4
   __TEXT.__swift5_acfuncs: 0xf0
-  __TEXT.__swift5_builtin: 0x230
+  __TEXT.__swift5_builtin: 0x244
   __TEXT.__swift5_mpenum: 0x80
-  __TEXT.__unwind_info: 0x17e28
+  __TEXT.__unwind_info: 0x17e58
   __TEXT.__eh_frame: 0x13b44
-  __DATA_CONST.__const: 0x32590
-  __DATA_CONST.__cfstring: 0x37f40
+  __DATA_CONST.__const: 0x325d0
+  __DATA_CONST.__cfstring: 0x380a0
   __DATA_CONST.__objc_classlist: 0x1570
   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0x858

   __DATA_CONST.__objc_arrayobj: 0x378
   __DATA_CONST.__objc_dictobj: 0xc8
   __DATA_CONST.__objc_doubleobj: 0x10
-  __DATA_CONST.__auth_got: 0x3d70
-  __DATA_CONST.__got: 0x4730
+  __DATA_CONST.__auth_got: 0x3d78
+  __DATA_CONST.__got: 0x4750
   __DATA_CONST.__auth_ptr: 0x1078
-  __DATA.__objc_const: 0x54818
-  __DATA.__objc_selrefs: 0x177f8
+  __DATA.__objc_const: 0x54848
+  __DATA.__objc_selrefs: 0x17818
   __DATA.__objc_ivar: 0x35f0
-  __DATA.__objc_data: 0x10450
-  __DATA.__data: 0x176f8
+  __DATA.__objc_data: 0x10470
+  __DATA.__data: 0x17728
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x25c10
-  __DATA.__common: 0xe90
+  __DATA.__bss: 0x25d10
+  __DATA.__common: 0xe98
   - /System/Library/Frameworks/CFNetwork.framework/CFNetwork
   - /System/Library/Frameworks/CoreBluetooth.framework/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 33327
-  Symbols:   3000
-  CStrings:  33960
+  Functions: 33357
+  Symbols:   3005
+  CStrings:  33979
 
Symbols:
+ _IDSGroupAgentAnqeQrtestAppSvcName
+ _IDSGroupAgentAnqeQrtestWatchAppSvcName
+ _IDSServiceNameAnqeQrtest
+ _IDSServiceNameAnqeQrtestWatch
+ _swift_release_x13
CStrings:
+ "%s: could not encode request ID as UUID bytes: %s"
+ "18:48:24"
+ "ASQUIC"
+ "Connections"
+ "Dec 11 2026"
+ "ExcessiveConnections"
+ "IDSBlastDoor: Dropping message %@ with %lu bulked payloads on topic %@ with constraint type %u"
+ "IDSDaemon - xpc_fd_dup failed for session %@, ignoring..."
+ "TI,N,VremoteDeviceVersion"
+ "Too many duplicate sessions (%lu) for service %@ with the same destinations. Aborting."
+ "disableAnqeQrtest is disabled by ServerBag!"
+ "disableAnqeQrtestWatch is disabled by ServerBag!"
+ "ids-disable-anqe-qrtest-over-QR-v2"
+ "ids-disable-anqe-qrtest-watch-over-QR-v2"
+ "ids-threshold-percentage-for-anqe-qrtest"
+ "ids-threshold-percentage-for-anqe-qrtest-watch"
+ "isAnqeQrtestSession:"
+ "isAnqeQrtestWatchSession:"
+ "isSecondaryHomeUser"
+ "remoteDeviceVersion"
+ "setInitialRemoteDeviceVersion:"
- "20:48:59"
- "Nov 17 2026"
```
