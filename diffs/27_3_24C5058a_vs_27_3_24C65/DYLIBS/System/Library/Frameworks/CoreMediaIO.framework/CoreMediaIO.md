## CoreMediaIO

> `/System/Library/Frameworks/CoreMediaIO.framework/CoreMediaIO`

```diff

 5634.62.2.0.0
-  __TEXT.__text: 0x3ec4c
+  __TEXT.__text: 0x3efb8
   __TEXT.__objc_methlist: 0x204c
   __TEXT.__const: 0xe8
   __TEXT.__gcc_except_tab: 0x145c
-  __TEXT.__cstring: 0x8795
-  __TEXT.__oslogstring: 0x4266
+  __TEXT.__cstring: 0x8815
+  __TEXT.__oslogstring: 0x42ae
   __TEXT.__dlopen_cstrs: 0xb8
-  __TEXT.__unwind_info: 0xc58
+  __TEXT.__unwind_info: 0xc60
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_superrefs: 0xd8
   __DATA_CONST.__got: 0x280
   __AUTH_CONST.__const: 0x340
-  __AUTH_CONST.__cfstring: 0x2140
+  __AUTH_CONST.__cfstring: 0x2160
   __AUTH_CONST.__objc_const: 0x3a20
   __AUTH_CONST.__auth_got: 0x0
   __DATA.__objc_ivar: 0x368

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1369
-  Symbols:   1856
-  CStrings:  1035
+  Functions: 1370
+  Symbols:   1859
+  CStrings:  1040
 
Symbols:
+ _SecTaskCopyValueForEntitlement
+ _cmio_captureClientHasEntitlementWithSecTask
+ _os_variant_has_internal_content
Functions:
~ _cmio_clientIsRunningInXCTestWithSecTask : 72 -> 148
+ _cmio_captureClientHasEntitlementWithSecTask
~ -[CMIOExtensionProviderHostContext setStreamPropertyValuesWithStreamID:propertyValues:reply:] : 704 -> 1164
CStrings:
+ "%s:%d:%s Error fetching entitlement: %@ - %@."
+ "%s:%d:%s SetProperty - %@"
+ "cmio_captureClientHasEntitlementWithSecTask"
+ "com.apple.coremedia"
+ "com.apple.private.avfoundation.capture.nonstandard-client.allow"
```
