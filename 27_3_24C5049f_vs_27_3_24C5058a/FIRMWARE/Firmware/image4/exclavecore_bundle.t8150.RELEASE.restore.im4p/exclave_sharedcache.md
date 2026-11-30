## exclave_sharedcache

> `Firmware/image4/exclavecore_bundle.t8150.RELEASE.restore.im4p/exclave_sharedcache`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_entry`
- `__TEXT.__chain_fixups`
- `__DATA.__TIGHTBEAM_VT`
- `__DATA.__TIGHTBEAM`
- `__DATA.__data`
- `__DATA.__mod_init_func`
- `__DATA.__auth_ptr`
- `__DATA.__shared_cache`
- `__DATA.__got`
- `__PDATA.__auth_ptr`
- `__PDATA.__data`
- `__PDATA.__shared_cache`

```diff

 1777.60.18.0.1
-  __TEXT.__text: 0x608b0c
+  __TEXT.__text: 0x60b788
   __TEXT.__lcxx_override: 0xe4
-  __TEXT.__cstring: 0x51cf1
+  __TEXT.__cstring: 0x51e21
   __TEXT.__const: 0x125c94
   __TEXT.__swift5_typeref: 0x14788
   __TEXT.__swift5_reflstr: 0x137e8

   __TEXT.__term_offsets: 0x0
   __TEXT.__thread_starts: 0x0
   __TEXT.__chain_fixups: 0xb8
-  __TEXT.__eh_frame: 0x361e8
+  __TEXT.__eh_frame: 0x36210
   __DATA.__TIGHTBEAM_VT: 0x8a0
   __DATA.__TIGHTBEAM: 0x238
-  __DATA.__const: 0x3f718
+  __DATA.__const: 0x3f748
   __DATA.__data: 0x19388
   __DATA.__mod_init_func: 0x40
   __DATA.__ENDPOINTS: 0x1b6ad

   __DATA.__bss: 0xe710
   __DATA.__common: 0x73a
   __PDATA.__auth_ptr: 0x280
-  __PDATA.__const: 0x6910
+  __PDATA.__const: 0x69a0
   __PDATA.__objc_imageinfo: 0x8
   __PDATA.__mod_init_func: 0x18
   __PDATA.__data: 0x2af0

   __PDATA.__common: 0x2578
   __DATA_CONST.__mod_init_func: 0x0
   __DATA_CONST.__mod_term_func: 0x0
-  Functions: 23303
+  Functions: 23318
   Symbols:   1
-  CStrings:  7515
+  CStrings:  7516
 
CStrings:
+ "Tightbeam array count overflows the array allocation size"
```
