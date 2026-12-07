## locationd

> `/usr/libexec/locationd`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__const`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_proto`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 3188.0.11.0.2
-  __TEXT.__text: 0x1b60984
-  __TEXT.__auth_stubs: 0x6950
-  __TEXT.__objc_stubs: 0x3f8a0
+  __TEXT.__text: 0x1b618e4
+  __TEXT.__auth_stubs: 0x6960
+  __TEXT.__objc_stubs: 0x3f8e0
   __TEXT.__init_offsets: 0xc24
-  __TEXT.__objc_methlist: 0x2efe0
+  __TEXT.__objc_methlist: 0x2f038
   __TEXT.__const: 0x1672b8
-  __TEXT.__gcc_except_tab: 0xdba14
-  __TEXT.__oslogstring: 0x299e77
-  __TEXT.__cstring: 0x215079
-  __TEXT.__objc_methname: 0x5ec3f
+  __TEXT.__gcc_except_tab: 0xdbabc
+  __TEXT.__oslogstring: 0x29a116
+  __TEXT.__cstring: 0x215139
+  __TEXT.__objc_methname: 0x5ecaf
   __TEXT.__objc_classname: 0x81a2
   __TEXT.__objc_methtype: 0x39f6e
   __TEXT.__dlopen_cstrs: 0x4a

   __TEXT.__swift5_proto: 0x50
   __TEXT.__swift5_assocty: 0x30
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x786e0
+  __TEXT.__unwind_info: 0x78730
   __TEXT.__eh_frame: 0x1078
-  __DATA_CONST.__const: 0xc3218
-  __DATA_CONST.__cfstring: 0x45d00
+  __DATA_CONST.__const: 0xc3228
+  __DATA_CONST.__cfstring: 0x45d20
   __DATA_CONST.__objc_classlist: 0x14f0
   __DATA_CONST.__objc_catlist: 0xc8
   __DATA_CONST.__objc_protolist: 0xe60

   __DATA_CONST.__objc_superrefs: 0x1330
   __DATA_CONST.__objc_arraydata: 0x1c68
   __DATA_CONST.__objc_dictobj: 0xb18
-  __DATA_CONST.__objc_intobj: 0x2e80
+  __DATA_CONST.__objc_intobj: 0x2e98
   __DATA_CONST.__objc_doubleobj: 0x160
   __DATA_CONST.__objc_arrayobj: 0x9d8
   __DATA_CONST.__objc_floatobj: 0x80
   __DATA_CONST.__linkguard: 0x15
-  __DATA_CONST.__auth_got: 0x34c8
+  __DATA_CONST.__auth_got: 0x34d0
   __DATA_CONST.__got: 0x26e0
   __DATA_CONST.__auth_ptr: 0x720
-  __DATA.__objc_const: 0x50770
-  __DATA.__objc_selrefs: 0x14108
+  __DATA.__objc_const: 0x50788
+  __DATA.__objc_selrefs: 0x14120
   __DATA.__objc_ivar: 0x3d0c
   __DATA.__objc_data: 0xd790
   __DATA.__data: 0x63178

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 115027
-  Symbols:   3016
-  CStrings:  86297
+  Functions: 115039
+  Symbols:   3017
+  CStrings:  86311
 
Symbols:
+ _csops_audittoken
CStrings:
+ "#Warning Odometer subscription refused, client not authorized, %@, %{public}p"
+ "21:29:34"
+ "21:37:59"
+ "CLDurianState2Faults"
+ "Client does not have appropriate entitlement to provide fitness machine data"
+ "DurianManagement/DidTransitionDeviceToState2"
+ "Nov 17 2026"
+ "Nov 17 2026 21:33:42"
+ "bool CLOdometerSubscription::isAuthorizedForOdometer()"
+ "csops failed for pid %d: %{darwin.errno}d"
+ "didTransitionTagToState2:withFaults:"
+ "didTransitionTagToState2:withFaults:forClient:"
+ "registerState2TagNotificationsForClient:"
+ "virtual bool CLDaemonClient::isClientPlatformBinary()"
+ "{\"msg%{public}.0s\":\"#Spi, connecting process isn't entitled, they shall not pass\", \"process\":%{public, location:escape_only}s}"
+ "{\"msg%{public}.0s\":\"#durian #shim #client didTransitionTagToState2\", \"tag\":%{private, location:escape_only}@, \"faults\":%{public}d}"
+ "{\"msg%{public}.0s\":\"#durian #shim registerState2TagNotificationsForClient\"}"
+ "{\"msg%{public}.0s\":\"Client does not have appropriate entitlement to provide fitness machine data\", \"ClientKeyPath\":%{public, location:escape_only}@}"
- "00:48:59"
- "00:57:30"
- "Nov 18 2026"
- "Nov 18 2026 00:52:38"
```
