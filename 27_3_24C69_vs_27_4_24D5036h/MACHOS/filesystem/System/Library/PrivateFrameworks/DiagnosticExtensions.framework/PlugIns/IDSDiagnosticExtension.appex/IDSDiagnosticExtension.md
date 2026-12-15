## IDSDiagnosticExtension

> `/System/Library/PrivateFrameworks/DiagnosticExtensions.framework/PlugIns/IDSDiagnosticExtension.appex/IDSDiagnosticExtension`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_capture`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_fieldmd`
- `__TEXT.__swift5_types`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-2003.300.71.0.0
-  __TEXT.__text: 0x164c
-  __TEXT.__auth_stubs: 0x4e0
-  __TEXT.__objc_stubs: 0x100
+2003.400.1.0.0
+  __TEXT.__text: 0x2044
+  __TEXT.__auth_stubs: 0x640
+  __TEXT.__objc_stubs: 0x180
   __TEXT.__objc_methlist: 0x64
-  __TEXT.__const: 0x128
-  __TEXT.__swift5_typeref: 0x98
-  __TEXT.__swift5_capture: 0x20
-  __TEXT.__objc_methtype: 0x83
-  __TEXT.__cstring: 0x124
-  __TEXT.__objc_methname: 0xfa
+  __TEXT.__const: 0x118
+  __TEXT.__swift5_typeref: 0xa4
+  __TEXT.__objc_methname: 0x146
   __TEXT.__objc_classname: 0x8e
+  __TEXT.__objc_methtype: 0xa3
   __TEXT.__constg_swiftt: 0x64
   __TEXT.__swift5_reflstr: 0x16
   __TEXT.__swift5_fieldmd: 0x44
+  __TEXT.__cstring: 0x204
+  __TEXT.__swift5_capture: 0x20
   __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0xe0
-  __DATA_CONST.__const: 0xc0
+  __TEXT.__unwind_info: 0xf0
+  __DATA_CONST.__const: 0xe8
   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__auth_got: 0x278
-  __DATA_CONST.__got: 0x68
+  __DATA_CONST.__auth_got: 0x328
+  __DATA_CONST.__got: 0xa0
   __DATA_CONST.__auth_ptr: 0x20
   __DATA.__objc_const: 0x120
-  __DATA.__objc_selrefs: 0x60
+  __DATA.__objc_selrefs: 0x80
   __DATA.__objc_data: 0x178
   __DATA.__data: 0x110
   - /System/Library/Frameworks/Foundation.framework/Foundation
   - /System/Library/PrivateFrameworks/DiagnosticExtensions.framework/DiagnosticExtensions
   - /System/Library/PrivateFrameworks/IDS.framework/IDS
+  - /System/Library/PrivateFrameworks/LoggingSupport.framework/LoggingSupport
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftCompression.dylib

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 37
-  Symbols:   76
-  CStrings:  29
+  Functions: 43
+  Symbols:   94
+  CStrings:  38
 
Symbols:
+ _OBJC_CLASS_$_NSFileManager
+ _OSLogCreateArchiveWithDictionary
+ ___stack_chk_fail
+ ___stack_chk_guard
+ _logarchive_key_base_size
+ _logarchive_key_base_time
+ _logarchive_key_path
+ _objc_release_x23
+ _objc_release_x24
+ _objc_retain_x9
+ _swift_arrayDestroy
+ _swift_release_x24
+ _swift_retain
+ _swift_willThrow
+ _xpc_dictionary_create
+ _xpc_dictionary_set_int64
+ _xpc_dictionary_set_string
+ _xpc_dictionary_set_uint64
CStrings:
+ "Failed to create IDS log archive (status %d)"
+ "IDS log archive warning: %{public}@"
+ "defaultManager"
+ "fileExistsAtPath:"
+ "predicate"
+ "removeItemAtPath:error:"
+ "setShouldCompress:"
+ "subsystem IN {\"com.apple.IDS\", \"com.apple.identityservicesd\", \"com.apple.Registration\", \"com.apple.Transport\"}"
+ "v16@?0r*8"
```
