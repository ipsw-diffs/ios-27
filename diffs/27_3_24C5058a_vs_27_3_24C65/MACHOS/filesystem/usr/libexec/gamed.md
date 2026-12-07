## gamed

> `/usr/libexec/gamed`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 821.2.11.0.0
-  __TEXT.__text: 0x2b1eb8
-  __TEXT.__auth_stubs: 0x4b40
-  __TEXT.__objc_stubs: 0x1c2c0
+  __TEXT.__text: 0x2b1f58
+  __TEXT.__auth_stubs: 0x4b50
+  __TEXT.__objc_stubs: 0x1c2e0
   __TEXT.__objc_methlist: 0xe73c
   __TEXT.__const: 0x136a0
   __TEXT.__objc_classname: 0x2aa7
-  __TEXT.__oslogstring: 0x19a59
+  __TEXT.__oslogstring: 0x19ab9
   __TEXT.__cstring: 0x19ba1
   __TEXT.__objc_methname: 0x24967
   __TEXT.__objc_methtype: 0x75ea

   __DATA_CONST.__objc_arraydata: 0x3e8
   __DATA_CONST.__objc_dictobj: 0x2d0
   __DATA_CONST.__objc_arrayobj: 0x168
-  __DATA_CONST.__auth_got: 0x25b8
+  __DATA_CONST.__auth_got: 0x25c0
   __DATA_CONST.__got: 0x22b0
   __DATA_CONST.__auth_ptr: 0xd30
   __DATA.__objc_const: 0x21598

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 12784
-  Symbols:   2584
-  CStrings:  10780
+  Functions: 12785
+  Symbols:   2585
+  CStrings:  10781
 
Symbols:
+ _GKURLResolvesInsideImageCache
CStrings:
+ "shouldAcceptNewConnection: rejecting untrusted signer claiming reserved bundleID=%@ (pid:%d)"
```
