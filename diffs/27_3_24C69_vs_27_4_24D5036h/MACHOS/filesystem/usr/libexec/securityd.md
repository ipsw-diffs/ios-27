## securityd

> `/usr/libexec/securityd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-62460.62.3.0.0
-  __TEXT.__text: 0x2750c0
+62460.80.43.0.0
+  __TEXT.__text: 0x2750f4
   __TEXT.__auth_stubs: 0x4400
   __TEXT.__objc_stubs: 0x1dee0
   __TEXT.__objc_methlist: 0x16050
   __TEXT.__const: 0x920
-  __TEXT.__cstring: 0x232bb
+  __TEXT.__cstring: 0x232bd
   __TEXT.__objc_methname: 0x2edfc
   __TEXT.__oslogstring: 0x3052a
   __TEXT.__swift5_typeref: 0x372
Functions:
~ sub_100002c4c : 10904 -> 10852
~ sub_100019d44 -> sub_100019d10 : 232 -> 196
~ sub_10019e1e4 -> sub_10019e18c : 668 -> 808
CStrings:
+ "client lacks entitlement %@"
- "object for key %s is NULL"
```
