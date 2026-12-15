## carkitd

> `/usr/libexec/carkitd`

### Sections with Same Size but Changed Content

- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-808.9.1.0.0
-  __TEXT.__text: 0x980c0
+809.2.0.0.0
+  __TEXT.__text: 0x98950
   __TEXT.__auth_stubs: 0x18f0
-  __TEXT.__objc_stubs: 0x11e40
-  __TEXT.__objc_methlist: 0x7e2c
-  __TEXT.__const: 0x712
-  __TEXT.__gcc_except_tab: 0x1a60
-  __TEXT.__cstring: 0x6b42
-  __TEXT.__objc_methname: 0x19694
-  __TEXT.__oslogstring: 0x11dc1
+  __TEXT.__objc_stubs: 0x11ec0
+  __TEXT.__objc_methlist: 0x7e64
+  __TEXT.__const: 0x722
+  __TEXT.__gcc_except_tab: 0x1a6c
+  __TEXT.__cstring: 0x6b72
+  __TEXT.__objc_methname: 0x19754
+  __TEXT.__oslogstring: 0x11ec1
   __TEXT.__objc_classname: 0x112b
   __TEXT.__objc_methtype: 0x4ace
   __TEXT.__dlopen_cstrs: 0x16e

   __TEXT.__swift5_proto: 0xc
   __TEXT.__swift5_types: 0x14
   __TEXT.__swift5_capture: 0x110
-  __TEXT.__unwind_info: 0x2290
-  __DATA_CONST.__const: 0x3758
-  __DATA_CONST.__cfstring: 0x8280
+  __TEXT.__unwind_info: 0x2288
+  __DATA_CONST.__const: 0x37a0
+  __DATA_CONST.__cfstring: 0x82a0
   __DATA_CONST.__objc_classlist: 0x2b0
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x280

   __DATA_CONST.__auth_got: 0xc88
   __DATA_CONST.__got: 0x9d0
   __DATA_CONST.__auth_ptr: 0xc0
-  __DATA.__objc_const: 0x14a88
-  __DATA.__objc_selrefs: 0x52d8
-  __DATA.__objc_ivar: 0x7f0
+  __DATA.__objc_const: 0x14ab8
+  __DATA.__objc_selrefs: 0x5300
+  __DATA.__objc_ivar: 0x7f4
   __DATA.__objc_data: 0x1d58
   __DATA.__data: 0x1e70
   __DATA.__bss: 0x340

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3485
+  Functions: 3492
   Symbols:   753
-  CStrings:  6966
+  CStrings:  6980
 
CStrings:
+ "CarPlay Tap-to-Radar banner: presented"
+ "Dictation banner was never presented; dismissing without a draft."
+ "Dictation banner: presented; arming idle timeout."
+ "Failed to remove screenshot %@: %@"
+ "Failed to remove stale screenshot %@: %@"
+ "Removed stale screenshot: %@"
+ "T@?,C,N,V_presentedHandler"
+ "_dictationPresentationTimeoutReached"
+ "_presentedHandler"
+ "_removeScreenshotsInFolder:createdBefore:"
+ "com.apple.carkit.taptoradarbanner.presented"
+ "presentedHandler"
+ "removeScreenshotAttachments"
+ "setPresentedHandler:"
```
