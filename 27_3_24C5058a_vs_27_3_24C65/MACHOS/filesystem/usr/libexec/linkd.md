## linkd

> `/usr/libexec/linkd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_protos`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`

```diff

 301.2.12.2.0
-  __TEXT.__text: 0xcddd8
-  __TEXT.__auth_stubs: 0x2a80
+  __TEXT.__text: 0xd10a4
+  __TEXT.__auth_stubs: 0x2ac0
   __TEXT.__objc_stubs: 0x27e0
   __TEXT.__objc_methlist: 0xdfc
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__const: 0x5e3a
-  __TEXT.__objc_classname: 0x909
-  __TEXT.__objc_methname: 0x3ffd
+  __TEXT.__const: 0x5f42
+  __TEXT.__objc_classname: 0x939
+  __TEXT.__objc_methname: 0x405d
   __TEXT.__objc_methtype: 0x189b
-  __TEXT.__constg_swiftt: 0x1d78
-  __TEXT.__swift5_typeref: 0x2e42
-  __TEXT.__swift5_reflstr: 0x1308
-  __TEXT.__swift5_fieldmd: 0x1710
+  __TEXT.__constg_swiftt: 0x1de0
+  __TEXT.__swift5_typeref: 0x2e92
+  __TEXT.__swift5_reflstr: 0x13a8
+  __TEXT.__swift5_fieldmd: 0x1790
   __TEXT.__swift5_builtin: 0x1cc
-  __TEXT.__swift5_capture: 0x2f18
+  __TEXT.__swift5_capture: 0x2f98
   __TEXT.__swift5_assocty: 0x2d0
-  __TEXT.__swift5_proto: 0x364
-  __TEXT.__swift5_types: 0x1d0
+  __TEXT.__swift5_proto: 0x368
+  __TEXT.__swift5_types: 0x1d8
   __TEXT.__swift_as_entry: 0x598
   __TEXT.__swift_as_ret: 0x570
   __TEXT.__swift_as_cont: 0x788
   __TEXT.__swift5_mpenum: 0x18
-  __TEXT.__cstring: 0x1d91
-  __TEXT.__oslogstring: 0x5136
+  __TEXT.__cstring: 0x1de1
+  __TEXT.__oslogstring: 0x52e6
   __TEXT.__swift5_protos: 0x68
-  __TEXT.__unwind_info: 0x3d50
-  __TEXT.__eh_frame: 0xa4f8
-  __DATA_CONST.__const: 0x9b20
-  __DATA_CONST.__objc_classlist: 0xe0
+  __TEXT.__unwind_info: 0x3db8
+  __TEXT.__eh_frame: 0xa5a8
+  __DATA_CONST.__const: 0x9d48
+  __DATA_CONST.__objc_classlist: 0xe8
   __DATA_CONST.__objc_protolist: 0x190
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0xc8
-  __DATA_CONST.__auth_got: 0x1548
-  __DATA_CONST.__got: 0xa98
-  __DATA_CONST.__auth_ptr: 0x1430
-  __DATA.__objc_const: 0x22a0
+  __DATA_CONST.__auth_got: 0x1568
+  __DATA_CONST.__got: 0xab0
+  __DATA_CONST.__auth_ptr: 0x1470
+  __DATA.__objc_const: 0x23f8
   __DATA.__objc_selrefs: 0xe38
   __DATA.__objc_data: 0x8e8
-  __DATA.__data: 0x3c40
+  __DATA.__data: 0x3d18
   __DATA.__bss: 0x5280
-  __DATA.__common: 0x320
+  __DATA.__common: 0x338
   - /System/Library/Frameworks/AppIntents.framework/AppIntents
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation
   - /System/Library/Frameworks/CoreLocation.framework/CoreLocation

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 5624
-  Symbols:   1206
-  CStrings:  1250
+  Functions: 5686
+  Symbols:   1212
+  CStrings:  1264
 
Symbols:
+ _$s10Foundation10CocoaErrorV4CodeV14fileNoSuchFileAEvgZ
+ _$s10Foundation10CocoaErrorV4CodeVSQAAMc
+ _$s10Foundation10CocoaErrorVAA21_BridgedStoredNSErrorAAMc
+ _$s10Foundation10CocoaErrorVMa
+ _$s8Dispatch0A3QoSV7utilityACvgZ
+ _$sSy10FoundationE8containsySbqd__SyRd__lF
CStrings:
+ "ExtensionEntitlementAudit: %{public}s (pid %{public}d) lacks both %{public}s and %{public}s, REJECTED"
+ "Failed to remove stream %{public}s: %@"
+ "Keeping transcript for %{public}s: bundle is back"
+ "No stream to remove for %{public}s"
+ "Refusing to remove stream with identifier: %{public}s"
+ "Removed stream %{public}s"
+ "Removed transcript for uninstalled bundle: %{public}s"
+ "_TtC10LinkDaemon29TranscriptCoordinatorObserver"
+ "com.apple.linkd.transcript.cleanup"
+ "deleteUninstalledBundleRecords"
+ "isBundleInstalled"
+ "removeDownstreamRecords"
+ "schedule"
+ "transcriptObservers"
```
