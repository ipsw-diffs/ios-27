## PhotoLibraryServices

> `/System/Library/PrivateFrameworks/PhotoLibraryServices.framework/PhotoLibraryServices`

```diff

 922.0.105.0.0
-  __TEXT.__text: 0x78e610
+  __TEXT.__text: 0x78eccc
   __TEXT.__delay_stubs: 0x40
   __TEXT.__delay_helper: 0xa4
   __TEXT.__objc_methlist: 0x459d4

   __TEXT.__swift5_assocty: 0xd8
   __TEXT.__swift5_proto: 0xa4
   __TEXT.__swift5_types: 0x54
-  __TEXT.__cstring: 0x6e3d5
+  __TEXT.__cstring: 0x6e409
   __TEXT.__swift5_capture: 0x188c
-  __TEXT.__oslogstring: 0x990f6
+  __TEXT.__oslogstring: 0x99212
   __TEXT.__swift5_mpenum: 0x10
-  __TEXT.__gcc_except_tab: 0x2261c
+  __TEXT.__gcc_except_tab: 0x22648
   __TEXT.__ustring: 0xa3a
-  __TEXT.__unwind_info: 0x16c18
+  __TEXT.__unwind_info: 0x16c20
   __TEXT.__eh_frame: 0x11c8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_arraydata: 0x1e48
   __DATA_CONST.__got: 0x5338
   __AUTH_CONST.__const: 0xa658
-  __AUTH_CONST.__cfstring: 0x538e0
+  __AUTH_CONST.__cfstring: 0x53900
   __AUTH_CONST.__objc_const: 0x715f8
   __AUTH_CONST.__weak_auth_got: 0x28
   __AUTH_CONST.__objc_intobj: 0x55b0

   __AUTH_CONST.__objc_doubleobj: 0x190
   __AUTH_CONST.__objc_dictobj: 0x320
   __AUTH_CONST.__objc_floatobj: 0x40
-  __AUTH_CONST.__auth_got: 0x2ba8
+  __AUTH_CONST.__auth_got: 0x2bb0
   __AUTH.__objc_data: 0x13510
   __AUTH.__data: 0x358
   __DATA.__objc_ivar: 0x3ef4

   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 29458
-  Symbols:   48706
-  CStrings:  22149
+  Symbols:   48707
+  CStrings:  22153
 
Symbols:
+ _PLIsCanonicalUUIDString
Functions:
~ -[PLAssetsdResourceService updateInternalResourcePath:objectURI:sandboxExtension:reply:] : 1332 -> 1568
~ +[PLAssetsdResourceService(Internal) reconnectResource:atURL:error:] : 496 -> 744
~ _PLModelMigrationActionRegistration_27 : 2400 -> 2412
~ -[PLModelMigrationAction_RelocateUBFOriginalResourceTypes relocateResource:] : 3284 -> 4512
CStrings:
+ "%{public}sOpening %@ for reconnect failed with error %@"
+ "%{public}sRefusing to bind a resource to a path the client can't read"
+ "%{public}sRelocateUBFOriginalResourceTypes: skipping resource whose move would escape the library on asset %{public}@"
+ "%{public}sRelocateUBFOriginalResourceTypes: skipping resource with non-canonical asset uuid"
+ "Reconnect attempt failed because path is not a file"
- "%{public}sGet file size for %@ failed with error %@"
```
