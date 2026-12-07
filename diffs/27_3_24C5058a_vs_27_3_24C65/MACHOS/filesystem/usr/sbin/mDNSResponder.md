## mDNSResponder

> `/usr/sbin/mDNSResponder`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

 3111.60.12.0.0
-  __TEXT.__text: 0x10ba3c
+  __TEXT.__text: 0x10ba70
   __TEXT.__auth_stubs: 0x2fc0
   __TEXT.__objc_stubs: 0x20c0
   __TEXT.__objc_methlist: 0x694
-  __TEXT.__cstring: 0x17b50
+  __TEXT.__cstring: 0x17ba0
   __TEXT.__const: 0x14f4
   __TEXT.__gcc_except_tab: 0x3a8
   __TEXT.__oslogstring: 0x2129e

   - /usr/lib/libxml2.2.dylib
   Functions: 1879
   Symbols:   4133
-  CStrings:  4787
+  CStrings:  4789
 
Functions:
~ _putRData : 2328 -> 2396
~ _SetRData : 4804 -> 4796
~ _SanityCheckBitMap : 180 -> 172
CStrings:
+ "SetRData: Malformed NAPTR rdlength %d, rr->rdlength %d, savelen %d, name %##s"
+ "SetRData: Malformed TSIG/TKEY rdlength %d, rr->rdlength %d, rlen %d, name %##s"
+ "putRData: invalid NSEC length %d"
+ "putRData: invalid NSEC window length %d, avail %d"
- "SetRData: Malformed NAPTR rdlength %d, rr->rdlength %d, bmaplen %d, name %##s"
- "SetRData: Malformed TSIG/TKEY rdlength %d, rr->rdlength %d, bmaplen %d, name %##s"
```
