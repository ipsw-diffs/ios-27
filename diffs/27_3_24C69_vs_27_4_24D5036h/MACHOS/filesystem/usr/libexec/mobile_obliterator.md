## mobile_obliterator

> `/usr/libexec/mobile_obliterator`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__gcc_except_tab`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-402.60.6.0.0
-  __TEXT.__text: 0x1c178
+402.80.2.0.0
+  __TEXT.__text: 0x1c3bc
   __TEXT.__auth_stubs: 0x1540
   __TEXT.__objc_stubs: 0x920
   __TEXT.__objc_methlist: 0x22c
-  __TEXT.__cstring: 0xb157
+  __TEXT.__cstring: 0xb1f7
   __TEXT.__const: 0x708
   __TEXT.__gcc_except_tab: 0x144
   __TEXT.__objc_methname: 0x847
   __TEXT.__objc_classname: 0x5b
   __TEXT.__objc_methtype: 0x19c
-  __TEXT.__unwind_info: 0x438
-  __DATA_CONST.__const: 0x6c0
-  __DATA_CONST.__cfstring: 0x2200
+  __TEXT.__unwind_info: 0x440
+  __DATA_CONST.__const: 0x6f0
+  __DATA_CONST.__cfstring: 0x22c0
   __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libutil.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 286
+  Functions: 289
   Symbols:   402
-  CStrings:  1438
+  CStrings:  1447
 
CStrings:
+ "%@ @%ld, start=%ld, sanitize=%s, Caller: %@, Reason: %@"
+ "%ld"
+ "%s done @%ld, start=%ld, Err:%d, By:%s, sanitize=%s"
+ "EndTimestamp"
+ "FailureCodes"
+ "SanitizeStatus"
+ "StartTimestamp"
+ "none"
+ "oblit-sanitize-status"
+ "oblit-start-time"
+ "success"
- "%@ @%ld, Caller: %@, Reason: %@"
- "%s done @%ld, Err:%d, By:%s"
```
