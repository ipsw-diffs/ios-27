## WeatherPoster

> `/private/var/staged_system_apps/WeatherPosterApp.app/Extensions/WeatherPoster.appex/WeatherPoster`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_builtin`
- `__TEXT.__objc_classname`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_entry`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`

```diff

-1516.1.0.0.0
-  __TEXT.__text: 0x4a9d8
-  __TEXT.__auth_stubs: 0x2070
+1526.0.0.0.0
+  __TEXT.__text: 0x47678
+  __TEXT.__auth_stubs: 0x20c0
   __TEXT.__objc_stubs: 0x1760
   __TEXT.__objc_methlist: 0xe80
-  __TEXT.__const: 0x2560
-  __TEXT.__constg_swiftt: 0xd0c
-  __TEXT.__swift5_typeref: 0x1030
-  __TEXT.__swift5_builtin: 0xa0
-  __TEXT.__swift5_reflstr: 0xd21
-  __TEXT.__swift5_fieldmd: 0xe48
-  __TEXT.__swift5_assocty: 0x1c8
-  __TEXT.__swift5_proto: 0x1b4
-  __TEXT.__swift5_types: 0xec
-  __TEXT.__objc_classname: 0x5d0
-  __TEXT.__objc_methname: 0x3dcd
-  __TEXT.__objc_methtype: 0x1387
-  __TEXT.__cstring: 0xa10
+  __TEXT.__const: 0x28e0
+  __TEXT.__swift5_typeref: 0x105c
+  __TEXT.__constg_swiftt: 0xd98
+  __TEXT.__swift5_reflstr: 0xe21
+  __TEXT.__swift5_fieldmd: 0xf4c
+  __TEXT.__swift5_proto: 0x1e8
+  __TEXT.__swift5_types: 0x108
+  __TEXT.__cstring: 0x9e0
+  __TEXT.__oslogstring: 0x3052
+  __TEXT.__swift5_assocty: 0x1f8
   __TEXT.__swift5_protos: 0x24
-  __TEXT.__swift5_capture: 0xc44
-  __TEXT.__oslogstring: 0x3055
+  __TEXT.__swift5_capture: 0x874
+  __TEXT.__objc_classname: 0x5d0
+  __TEXT.__objc_methname: 0x3e05
   __TEXT.__swift_as_entry: 0x28
   __TEXT.__swift_as_ret: 0x24
   __TEXT.__swift_as_cont: 0x24
+  __TEXT.__swift5_builtin: 0xa0
+  __TEXT.__objc_methtype: 0x1397
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__unwind_info: 0x1080
-  __TEXT.__eh_frame: 0xa00
-  __DATA_CONST.__const: 0x3030
+  __TEXT.__unwind_info: 0x10b8
+  __TEXT.__eh_frame: 0x830
+  __DATA_CONST.__const: 0x2980
   __DATA_CONST.__objc_classlist: 0xc0
   __DATA_CONST.__objc_protolist: 0xf8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x80
-  __DATA_CONST.__auth_got: 0x1040
-  __DATA_CONST.__got: 0x550
-  __DATA_CONST.__auth_ptr: 0x628
+  __DATA_CONST.__auth_got: 0x1068
+  __DATA_CONST.__got: 0x568
+  __DATA_CONST.__auth_ptr: 0x618
   __DATA.__objc_const: 0x2708
   __DATA.__objc_selrefs: 0xcd8
   __DATA.__objc_data: 0xaa8
-  __DATA.__data: 0x20c8
-  __DATA.__bss: 0x2f00
+  __DATA.__data: 0x1e30
+  __DATA.__bss: 0x3900
   __DATA.__common: 0x1f0
   - /System/Library/Frameworks/Combine.framework/Combine
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1824
-  Symbols:   302
-  CStrings:  982
+  Functions: 2000
+  Symbols:   306
+  CStrings:  983
 
Symbols:
+ _free
+ _objc_retain_x27
+ _swift_coroFrameAlloc
+ _swift_isaMask
CStrings:
+ "Initializing with data=%{public}s %s, location=%{private,mask.hash}s"
+ "Poster data changed to a transient error, and cached data is no longer usable - will update to show error; error=%{public}s, currentData=%{public}s %s"
+ "Poster data changed to a transient error, but cached data is recent - will continue to show existing data; error=%{public}s, currentData=%{public}s %s"
+ "Poster data changed to a transient error, but cached data is updatable - will update to show new time of day; error=%{public}s, currentData=%{public}s %s"
+ "Poster has data but no recent weather; model=%{public}s %s"
+ "Render was postponed because extended session was not granted; data=%{public}s %s, location=%{private,mask.hash}s"
+ "Rendering poster; data=%{public}s %s"
+ "Update task successfully fetched current weather for location=%{private,mask.hash}s; data=%{public}s %s"
+ "Updating looks to reflect latest data; data=%{public}s %s, location=%{private,mask.hash}s"
+ "Updating to reflect the latest data; data=%{public}s %s, location=%{private,mask.hash}s, screen=%{public}s"
+ "unloaded"
- "Initializing with data=%{public}s, location=%{private,mask.hash}s"
- "Poster data changed to a transient error, and cached data is no longer usable - will update to show error; error=%{public}s, currentData=%{public}s"
- "Poster data changed to a transient error, but cached data is recent - will continue to show existing data; error=%{public}s, currentData=%{public}s"
- "Poster data changed to a transient error, but cached data is updatable - will update to show new time of day; error=%{public}s, currentData=%{public}s"
- "Poster has data but no recent weather; model=%{public}s"
- "Render was postponed because extended session was not granted; data=%{public}s, location=%{private,mask.hash}s"
- "Rendering poster; data=%{public}s"
- "Update task successfully fetched current weather for location=%{private,mask.hash}s; data=%{public}s"
- "Updating looks to reflect latest data; data=%{public}s, location=%{private,mask.hash}s"
- "Updating to reflect the latest data; data=%{public}s, location=%{private,mask.hash}s, screen=%{public}s"
```
