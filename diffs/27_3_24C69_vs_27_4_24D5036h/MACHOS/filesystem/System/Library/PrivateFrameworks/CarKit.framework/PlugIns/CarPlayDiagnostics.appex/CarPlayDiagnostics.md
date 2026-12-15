## CarPlayDiagnostics

> `/System/Library/PrivateFrameworks/CarKit.framework/PlugIns/CarPlayDiagnostics.appex/CarPlayDiagnostics`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__objc_classlist`
- `__DATA.__objc_const`
- `__DATA.__objc_data`

```diff

-808.9.1.0.0
-  __TEXT.__text: 0x8a8
+809.2.0.0.0
+  __TEXT.__text: 0x9fc
   __TEXT.__auth_stubs: 0x150
-  __TEXT.__objc_stubs: 0x2c0
-  __TEXT.__objc_methlist: 0x44
-  __TEXT.__const: 0x48
-  __TEXT.__oslogstring: 0xd4
-  __TEXT.__cstring: 0x2b
+  __TEXT.__objc_stubs: 0x340
+  __TEXT.__objc_methlist: 0x50
+  __TEXT.__const: 0x50
+  __TEXT.__oslogstring: 0x107
+  __TEXT.__cstring: 0x4e
   __TEXT.__objc_classname: 0x1c
-  __TEXT.__objc_methname: 0x211
-  __TEXT.__objc_methtype: 0x13
-  __TEXT.__unwind_info: 0x60
-  __DATA_CONST.__cfstring: 0x20
+  __TEXT.__objc_methname: 0x25c
+  __TEXT.__objc_methtype: 0x1e
+  __TEXT.__unwind_info: 0x68
+  __DATA_CONST.__cfstring: 0x60
   __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__auth_got: 0xb0
   __DATA_CONST.__got: 0x58
   __DATA.__objc_const: 0x90
-  __DATA.__objc_selrefs: 0xc0
+  __DATA.__objc_selrefs: 0xe0
   __DATA.__objc_data: 0x50
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Foundation

   - /usr/lib/libMemoryResourceException.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 5
+  Functions: 6
   Symbols:   44
-  CStrings:  32
+  CStrings:  40
 
Symbols:
+ _objc_release_x27
+ _objc_retain_x22
- _objc_release_x24
- _objc_retain_x21
Functions:
~ sub_100000eac : 476 -> 588
+ sub_1000010f8
CStrings:
+ "B24@0:8@16"
+ "CarPlayScreenshot"
+ "DeviceScreenshot"
+ "diagnostic extension: skipping stale screenshot %@"
+ "hasPrefix:"
+ "isStaleScreenshotAtPath:"
+ "lastPathComponent"
+ "timeIntervalSinceNow"
```
