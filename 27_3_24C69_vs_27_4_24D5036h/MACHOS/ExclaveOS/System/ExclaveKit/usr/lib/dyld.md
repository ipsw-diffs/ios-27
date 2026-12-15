## dyld

> `/System/ExclaveKit/usr/lib/dyld`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__AUTH_CONST.__const`
- `__AUTH.__data`
- `__DATA.__data`
- `__DATA_DIRTY.__all_image_info`

```diff

-27200.1.0.0.0
-  __TEXT.__text: 0x5ce00
+27300.0.0.0.0
+  __TEXT.__text: 0x5cdd0
   __TEXT.__const: 0x1c0ac
-  __TEXT.__cstring: 0xe7d1
+  __TEXT.__cstring: 0xe7fc
   __TEXT.__unwind_info: 0x1ed8
   __TEXT.__eh_frame: 0x48
   __DATA_CONST.__const: 0xb50

   __DATA.__bss: 0xba408
   __DATA_DIRTY.__all_image_info: 0x170
   Functions: 2771
-  Symbols:   2218
-  CStrings:  1479
+  Symbols:   2219
+  CStrings:  1478
 
Symbols:
+ _xrt__thread_info
CStrings:
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveKit.iPhoneOS.platform/Developer/SDKs/ExclaveKit.iPhoneOS27.4.Internal.sdk/System/ExclaveKit/usr/include/xrt/thread.h"
+ "/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/ExclavePlatform_extra_exclavekit/xrt/xrt/include/thread.h"
+ "27300"
+ "xrt__thread_assign_ecid"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveKit.iPhoneOS.platform/Developer/SDKs/ExclaveKit.iPhoneOS27.3.Internal.sdk/System/ExclaveKit/usr/include/xrt/thread.h"
- "27200.1"
- "Unexpected L4_Error: %s(%zu) err='L4_Ec_SetId(new_thread->ec, new_thread->thread_info.ecid)'"
- "_thread_configure"
- "xrt__thread_context_create"
```
