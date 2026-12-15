## ReportCrash

> `/System/Library/CoreServices/ReportCrash`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1056.62.1.0.0
-  __TEXT.__text: 0x4e5e0
+1056.80.4.0.0
+  __TEXT.__text: 0x4e838
   __TEXT.__auth_stubs: 0x2530
-  __TEXT.__objc_stubs: 0x4060
-  __TEXT.__objc_methlist: 0xfd0
-  __TEXT.__cstring: 0x5c4b
+  __TEXT.__objc_stubs: 0x40e0
+  __TEXT.__objc_methlist: 0x1000
+  __TEXT.__cstring: 0x5c6b
   __TEXT.__const: 0x1100
-  __TEXT.__objc_methname: 0x4770
-  __TEXT.__oslogstring: 0x2d31
+  __TEXT.__objc_methname: 0x4870
+  __TEXT.__oslogstring: 0x2db1
   __TEXT.__objc_classname: 0x2b4
-  __TEXT.__objc_methtype: 0xb7e
+  __TEXT.__objc_methtype: 0xb8e
   __TEXT.__gcc_except_tab: 0x3e4
   __TEXT.__dlopen_cstrs: 0xa5
   __TEXT.__swift5_typeref: 0x5e4

   __TEXT.__swift_as_entry: 0x8
   __TEXT.__swift_as_ret: 0x8
   __TEXT.__swift_as_cont: 0xc
-  __TEXT.__unwind_info: 0xc58
+  __TEXT.__unwind_info: 0xc60
   __TEXT.__eh_frame: 0x670
   __DATA_CONST.__const: 0x1950
-  __DATA_CONST.__cfstring: 0x7e20
+  __DATA_CONST.__cfstring: 0x7e40
   __DATA_CONST.__objc_classlist: 0x80
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x10

   __DATA_CONST.__auth_got: 0x12a8
   __DATA_CONST.__got: 0x580
   __DATA_CONST.__auth_ptr: 0x338
-  __DATA.__objc_const: 0x2680
-  __DATA.__objc_selrefs: 0x1170
-  __DATA.__objc_ivar: 0x288
+  __DATA.__objc_const: 0x26e0
+  __DATA.__objc_selrefs: 0x11a0
+  __DATA.__objc_ivar: 0x290
   __DATA.__objc_data: 0x918
   __DATA.__data: 0x9f8
   __DATA.__crash_info: 0x148

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1081
+  Functions: 1085
   Symbols:   869
-  CStrings:  2291
+  CStrings:  2305
 
CStrings:
+ "@32@0:8@16^@24"
+ "T@\"NSString\",R,N,V_containingAppBundleID"
+ "T@\"NSString\",R,N,V_containingAppTeamID"
+ "_containingAppBundleID"
+ "_containingAppTeamID"
+ "app extension %{public}@ is contained by app %{public}@"
+ "bundleIdentifier"
+ "containingAppBundleID"
+ "containingAppTeamID"
+ "containingBundleRecordForAppExtensionBundleURL:error:"
+ "loadContainingAppInfo"
+ "no containing app for app extension %{public}@: %{public}@"
+ "not registered with LaunchServices"
+ "teamIdentifier"
```
