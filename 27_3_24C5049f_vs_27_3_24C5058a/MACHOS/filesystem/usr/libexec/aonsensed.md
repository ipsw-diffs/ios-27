## aonsensed

> `/usr/libexec/aonsensed`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_entry`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 131.0.3.0.0
-  __TEXT.__text: 0x4096a4
-  __TEXT.__auth_stubs: 0x3460
+  __TEXT.__text: 0x4096f0
+  __TEXT.__auth_stubs: 0x3470
   __TEXT.__objc_stubs: 0xf80
   __TEXT.__objc_methlist: 0x45c
   __TEXT.__const: 0x37290

   __DATA_CONST.__objc_protolist: 0xa8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x58
-  __DATA_CONST.__auth_got: 0x1a40
+  __DATA_CONST.__auth_got: 0x1a48
   __DATA_CONST.__got: 0x8a0
   __DATA_CONST.__auth_ptr: 0x1cd8
   __DATA.__objc_const: 0xc388

   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 27121
-  Symbols:   1300
+  Symbols:   1301
   CStrings:  4453
 
Symbols:
+ _$s9Tightbeam0A15DecoderProtocolPAARi_zrlE16decodeArrayCount2ofs6UInt64Vqd__m_tlF
Functions:
~ sub_10007cb3c : 776 -> 808
~ sub_10007d600 -> sub_10007d620 : 776 -> 808
~ sub_10007fc78 -> sub_10007fcb8 : 912 -> 944
~ sub_100080330 -> sub_100080390 : 776 -> 808
~ sub_100080974 -> sub_1000809f4 : 4700 -> 4624
~ sub_100082854 -> sub_100082888 : 956 -> 980
```
