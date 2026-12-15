## rapportd

> `/usr/libexec/rapportd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_acfuncs`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-751.300.71.0.0
-  __TEXT.__text: 0x1b1d6c
+751.400.1.0.0
+  __TEXT.__text: 0x1b1d94
   __TEXT.__auth_stubs: 0x3ac0
   __TEXT.__objc_stubs: 0x14720
-  __TEXT.__objc_methlist: 0xae90
+  __TEXT.__objc_methlist: 0xae80
   __TEXT.__const: 0x6840
-  __TEXT.__cstring: 0x3f136
+  __TEXT.__cstring: 0x3f126
   __TEXT.__objc_classname: 0x11cf
   __TEXT.__objc_methtype: 0x4fa1
   __TEXT.__gcc_except_tab: 0x265c

   __TEXT.__swift5_protos: 0x4
   __TEXT.__swift5_acfuncs: 0x104
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x5ef0
+  __TEXT.__unwind_info: 0x5ef8
   __TEXT.__eh_frame: 0x51fc
   __DATA_CONST.__const: 0x8bf8
   __DATA_CONST.__cfstring: 0xa700
Functions:
~ sub_100088808 : 156 -> 332
~ sub_1000888a4 -> sub_100088954 : 128 -> 100
~ sub_100088924 -> sub_1000889b8 : 176 -> 128
~ sub_1000889d4 -> sub_100088a38 : 156 -> 176
~ sub_100088a70 -> sub_100088ae8 : 272 -> 156
~ sub_100088b80 -> sub_100088b84 : 172 -> 272
~ sub_10019e424 -> sub_10019e48c : 64 -> 68
~ sub_10019e464 -> sub_10019e4d0 : 136 -> 64
~ sub_10019e4ec -> sub_10019e510 : 132 -> 136
CStrings:
+ "-[RPNWConnection dealloc]"
- "+[RPNWConnection removeConnection:]"
```
