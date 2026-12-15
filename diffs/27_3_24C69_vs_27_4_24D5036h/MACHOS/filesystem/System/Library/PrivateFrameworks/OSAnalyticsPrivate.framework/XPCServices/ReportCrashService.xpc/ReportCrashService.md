## ReportCrashService

> `/System/Library/PrivateFrameworks/OSAnalyticsPrivate.framework/XPCServices/ReportCrashService.xpc/ReportCrashService`

### Sections with Same Size but Changed Content

- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`

```diff

-1056.62.1.0.0
-  __TEXT.__text: 0x538fc
-  __TEXT.__auth_stubs: 0x2710
-  __TEXT.__objc_stubs: 0x3e20
-  __TEXT.__objc_methlist: 0x104c
-  __TEXT.__const: 0x12f0
-  __TEXT.__cstring: 0x5b15
-  __TEXT.__objc_methname: 0x485d
-  __TEXT.__oslogstring: 0x348e
+1056.80.4.0.0
+  __TEXT.__text: 0x54820
+  __TEXT.__auth_stubs: 0x2720
+  __TEXT.__objc_stubs: 0x3ee0
+  __TEXT.__objc_methlist: 0x107c
+  __TEXT.__const: 0x1310
+  __TEXT.__cstring: 0x5b35
+  __TEXT.__objc_methname: 0x498d
+  __TEXT.__oslogstring: 0x35ee
   __TEXT.__objc_classname: 0x4d1
-  __TEXT.__objc_methtype: 0xd71
+  __TEXT.__objc_methtype: 0xd81
   __TEXT.__gcc_except_tab: 0x3e4
   __TEXT.__dlopen_cstrs: 0xa5
   __TEXT.__swift5_typeref: 0x75e
   __TEXT.__swift5_capture: 0x2a4
   __TEXT.__constg_swiftt: 0x4e8
   __TEXT.__swift5_builtin: 0x3c
-  __TEXT.__swift5_reflstr: 0x597
-  __TEXT.__swift5_fieldmd: 0x840
+  __TEXT.__swift5_reflstr: 0x5f7
+  __TEXT.__swift5_fieldmd: 0x864
   __TEXT.__swift5_assocty: 0x48
   __TEXT.__swift5_proto: 0x9c
   __TEXT.__swift5_types: 0x64
   __TEXT.__swift_as_entry: 0x1c
   __TEXT.__swift_as_ret: 0x24
   __TEXT.__swift_as_cont: 0x40
-  __TEXT.__unwind_info: 0xce8
-  __TEXT.__eh_frame: 0xa48
-  __DATA_CONST.__const: 0x1998
-  __DATA_CONST.__cfstring: 0x7b00
+  __TEXT.__unwind_info: 0xcf0
+  __TEXT.__eh_frame: 0xa58
+  __DATA_CONST.__const: 0x19a8
+  __DATA_CONST.__cfstring: 0x7b20
   __DATA_CONST.__objc_classlist: 0x90
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x38

   __DATA_CONST.__objc_arraydata: 0x3a0
   __DATA_CONST.__objc_arrayobj: 0x210
   __DATA_CONST.__objc_dictobj: 0x230
-  __DATA_CONST.__auth_got: 0x1398
+  __DATA_CONST.__auth_got: 0x13a0
   __DATA_CONST.__got: 0x5a0
   __DATA_CONST.__auth_ptr: 0x360
-  __DATA.__objc_const: 0x2c10
-  __DATA.__objc_selrefs: 0x1158
-  __DATA.__objc_ivar: 0x280
+  __DATA.__objc_const: 0x2c70
+  __DATA.__objc_selrefs: 0x1188
+  __DATA.__objc_ivar: 0x288
   __DATA.__objc_data: 0x958
-  __DATA.__data: 0xcd0
+  __DATA.__data: 0xce0
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0x1530
   __DATA.__common: 0x28

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1131
-  Symbols:   623
-  CStrings:  2323
+  Functions: 1136
+  Symbols:   624
+  CStrings:  2340
 
Symbols:
+ _objc_retain_x28
CStrings:
+ " Containing app: %{public}s"
+ "@32@0:8@16^@24"
+ "T@\"NSString\",R,N,V_containingAppBundleID"
+ "T@\"NSString\",R,N,V_containingAppTeamID"
+ "[*] Ignoring containing app %{public}s: team '%{public}s' != crashing process team '%{public}s'"
+ "[*] Not invoking extensions: the process that crashed is crash reporter extension %{public}s"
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
