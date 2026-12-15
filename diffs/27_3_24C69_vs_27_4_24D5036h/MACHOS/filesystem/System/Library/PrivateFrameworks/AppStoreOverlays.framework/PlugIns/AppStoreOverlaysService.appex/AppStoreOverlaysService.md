## AppStoreOverlaysService

> `/System/Library/PrivateFrameworks/AppStoreOverlays.framework/PlugIns/AppStoreOverlaysService.appex/AppStoreOverlaysService`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-27.2.10.0.0
+27.3.2.0.0
   __TEXT.__text: 0x159f4
   __TEXT.__auth_stubs: 0xf60
   __TEXT.__objc_stubs: 0x2e40

   __TEXT.__swift5_types: 0x34
   __TEXT.__swift5_capture: 0x10
   __TEXT.__unwind_info: 0x6a0
-  __DATA_CONST.__const: 0x880
+  __DATA_CONST.__const: 0x888
   __DATA_CONST.__cfstring: 0x380
   __DATA_CONST.__objc_classlist: 0xe0
   __DATA_CONST.__objc_protolist: 0x90

   - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftCoreMIDI.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
+  - /usr/lib/swift/libswiftIntents.dylib
   - /usr/lib/swift/libswiftMetal.dylib
   - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib

   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 542
-  Symbols:   309
+  Symbols:   310
   CStrings:  834
 
Symbols:
+ __swift_FORCE_LOAD_$_swiftIntents
```
