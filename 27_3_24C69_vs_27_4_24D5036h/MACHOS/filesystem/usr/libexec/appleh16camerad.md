## appleh16camerad

> `/usr/libexec/appleh16camerad`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-6.203.1.0.0
-  __TEXT.__text: 0x84f40
-  __TEXT.__auth_stubs: 0x1fd0
+6.301.0.0.0
+  __TEXT.__text: 0x85324
+  __TEXT.__auth_stubs: 0x1fe0
   __TEXT.__objc_stubs: 0x1400
   __TEXT.__objc_methlist: 0x270
-  __TEXT.__gcc_except_tab: 0x2118
+  __TEXT.__gcc_except_tab: 0x2114
   __TEXT.__const: 0x2dc0
-  __TEXT.__cstring: 0x8bbe
-  __TEXT.__oslogstring: 0x5fb6
+  __TEXT.__cstring: 0x8be7
+  __TEXT.__oslogstring: 0x602d
   __TEXT.__objc_methname: 0x1590
   __TEXT.__objc_classname: 0x88
   __TEXT.__objc_methtype: 0x1121
-  __TEXT.__unwind_info: 0x15a8
-  __DATA_CONST.__const: 0xb710
+  __TEXT.__unwind_info: 0x15b8
+  __DATA_CONST.__const: 0xb790
   __DATA_CONST.__cfstring: 0x33a0
   __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_protolist: 0x18

   __DATA_CONST.__objc_intobj: 0x138
   __DATA_CONST.__objc_arraydata: 0x58
   __DATA_CONST.__objc_arrayobj: 0x60
-  __DATA_CONST.__auth_got: 0xff8
+  __DATA_CONST.__auth_got: 0x1000
   __DATA_CONST.__got: 0xbc8
   __DATA_CONST.__auth_ptr: 0x60
   __DATA.__objc_const: 0x5c8

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libtailspin.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1713
-  Symbols:   903
-  CStrings:  2041
+  Functions: 1719
+  Symbols:   904
+  CStrings:  2045
 
Symbols:
+ _dispatch_time
CStrings:
+ "%s - GMC cache ready: projector version %d, front AF %d\n"
+ "%s - GMC: projector info refresh did not complete in %d msec\n"
+ "6.301"
+ "RefreshOnPowerThread"
+ "com.apple.gmc.refresh"
- "6.203.1"
```
