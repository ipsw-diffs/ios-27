## diskimagesiod

> `/usr/libexec/diskimagesiod`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__objc_methtype`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 598.60.3.0.0
-  __TEXT.__text: 0x1f078c
+  __TEXT.__text: 0x1f0b34
   __TEXT.__auth_stubs: 0x2450
-  __TEXT.__objc_stubs: 0x6860
-  __TEXT.__objc_methlist: 0x3a1c
-  __TEXT.__gcc_except_tab: 0x1bea4
+  __TEXT.__objc_stubs: 0x68c0
+  __TEXT.__objc_methlist: 0x3a34
+  __TEXT.__gcc_except_tab: 0x1bf3c
   __TEXT.__const: 0x175e7
-  __TEXT.__cstring: 0x1759c
-  __TEXT.__oslogstring: 0x2e04
-  __TEXT.__objc_methname: 0x78fe
+  __TEXT.__cstring: 0x175aa
+  __TEXT.__oslogstring: 0x2e35
+  __TEXT.__objc_methname: 0x7952
   __TEXT.__objc_classname: 0x667
   __TEXT.__objc_methtype: 0x27fa
   __TEXT.__constg_swiftt: 0x60

   __TEXT.__unwind_info: 0xe170
   __TEXT.__eh_frame: 0xf0
   __DATA_CONST.__const: 0x394b8
-  __DATA_CONST.__cfstring: 0x4c60
+  __DATA_CONST.__cfstring: 0x4c80
   __DATA_CONST.__objc_classlist: 0x248
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x58

   __DATA_CONST.__auth_got: 0x1240
   __DATA_CONST.__got: 0x628
   __DATA_CONST.__auth_ptr: 0x48
-  __DATA.__objc_const: 0x5a18
-  __DATA.__objc_selrefs: 0x1f08
-  __DATA.__objc_ivar: 0x318
+  __DATA.__objc_const: 0x5a48
+  __DATA.__objc_selrefs: 0x1f18
+  __DATA.__objc_ivar: 0x31c
   __DATA.__objc_data: 0x1750
   __DATA.__data: 0xde0
   __DATA.__bss: 0x260

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/local/lib/libcurl.4.dylib
-  Functions: 11538
+  Functions: 11540
   Symbols:   800
-  CStrings:  4053
+  CStrings:  4058
 
CStrings:
+ "%.*s: Not a pstack (cannot open input, errno=%d)"
+ "T@\"FileLocalXPC\",&,N,V_pstackBackend"
+ "_pstackBackend"
+ "pstackBackend"
+ "setPstackBackend:"
```
