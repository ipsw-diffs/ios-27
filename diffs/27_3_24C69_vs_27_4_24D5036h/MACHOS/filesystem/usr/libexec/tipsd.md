## tipsd

> `/usr/libexec/tipsd`

### Sections with Same Size but Changed Content

- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-866.3.3.0.0
-  __TEXT.__text: 0x18e44
+866.4.2.0.0
+  __TEXT.__text: 0x1938c
   __TEXT.__auth_stubs: 0xd90
-  __TEXT.__objc_stubs: 0x2ec0
-  __TEXT.__objc_methlist: 0xd88
-  __TEXT.__const: 0x374
+  __TEXT.__objc_stubs: 0x2f80
+  __TEXT.__objc_methlist: 0xdc0
+  __TEXT.__const: 0x37c
   __TEXT.__gcc_except_tab: 0x4bc
-  __TEXT.__cstring: 0xe8c
-  __TEXT.__objc_methname: 0x3858
-  __TEXT.__oslogstring: 0x1768
+  __TEXT.__cstring: 0xefc
+  __TEXT.__objc_methname: 0x3994
+  __TEXT.__oslogstring: 0x181a
   __TEXT.__objc_classname: 0x225
-  __TEXT.__objc_methtype: 0x11f9
+  __TEXT.__objc_methtype: 0x1229
   __TEXT.__swift5_entry: 0x8
   __TEXT.__swift5_typeref: 0x25b
   __TEXT.__swift5_capture: 0x2c4

   __TEXT.__swift_as_entry: 0x38
   __TEXT.__swift_as_ret: 0x3c
   __TEXT.__swift_as_cont: 0xac
-  __TEXT.__unwind_info: 0x710
+  __TEXT.__unwind_info: 0x728
   __TEXT.__eh_frame: 0xa28
-  __DATA_CONST.__const: 0xdb8
-  __DATA_CONST.__cfstring: 0x880
+  __DATA_CONST.__const: 0xdf8
+  __DATA_CONST.__cfstring: 0x900
   __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_protolist: 0x98
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_superrefs: 0x10
   __DATA_CONST.__objc_intobj: 0x60
   __DATA_CONST.__auth_got: 0x6d8
-  __DATA_CONST.__got: 0x400
+  __DATA_CONST.__got: 0x418
   __DATA_CONST.__auth_ptr: 0xe8
-  __DATA.__objc_const: 0xc70
-  __DATA.__objc_selrefs: 0xee0
+  __DATA.__objc_const: 0xc78
+  __DATA.__objc_selrefs: 0xf18
   __DATA.__objc_ivar: 0x68
   __DATA.__objc_data: 0xf0
   __DATA.__data: 0x660

   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 492
-  Symbols:   404
-  CStrings:  930
+  Functions: 500
+  Symbols:   407
+  CStrings:  946
 
Symbols:
+ _OBJC_CLASS_$_NSPredicate
+ _OBJC_CLASS_$_TPSRegulatoryOnDemandFetcher
+ _TPSRegulatoryImageErrorDomain
CStrings:
+ "Activation eLabel fetch finished, light %d, dark %d, error %@"
+ "BuildVersion"
+ "Launch eLabel fetch finished, light %d, dark %d, error %@"
+ "TPSRegulatoryLaunchFetchBuildVersion"
+ "XPC: fetchLatestELabelURLsForCurrentDeviceWithTimeout: %f"
+ "com.apple.mobile.lockdown.activation_state"
+ "eLabelType == %@"
+ "fetchLatestELabelURLsForCurrentDeviceWithTimeout:completion:"
+ "fetchLatestELabelURLsForCurrentDeviceWithTimeout:completionHandler:"
+ "fetchLatestRegulatoryContentForActivationStateChange"
+ "fetchRegulatoryContentIfMissing"
+ "filteredArrayUsingPredicate:"
+ "handleNotifydMatchingEventWithName:multiuserModeOn:"
+ "predicateWithFormat:"
+ "v32@0:8d16@?24"
+ "v32@0:8d16@?<v@?@\"NSURL\"@\"NSURL\"@\"NSError\">24"
```
