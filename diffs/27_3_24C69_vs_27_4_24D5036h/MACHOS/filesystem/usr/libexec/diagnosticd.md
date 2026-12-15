## diagnosticd

> `/usr/libexec/diagnosticd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__os_assumes_log`

```diff

-1966.60.8.0.0
-  __TEXT.__text: 0x9d6c
-  __TEXT.__auth_stubs: 0x1080
+1966.80.4.0.0
+  __TEXT.__text: 0x9cb4
+  __TEXT.__auth_stubs: 0x1090
   __TEXT.__objc_stubs: 0x460
   __TEXT.__objc_methlist: 0x50
   __TEXT.__const: 0x470
-  __TEXT.__cstring: 0x1d32
+  __TEXT.__cstring: 0x1d56
   __TEXT.__objc_methname: 0x33c
   __TEXT.__objc_classname: 0xe
   __TEXT.__objc_methtype: 0x50

   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x8
   __DATA_CONST.__objc_intobj: 0x30
-  __DATA_CONST.__auth_got: 0x848
+  __DATA_CONST.__auth_got: 0x850
   __DATA_CONST.__got: 0x138
   __DATA_CONST.__auth_ptr: 0x18
   __DATA.__objc_const: 0x100

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
   Functions: 119
-  Symbols:   313
+  Symbols:   314
   CStrings:  287
 
Symbols:
+ __os_activity_stream_entry_v2_ingest
+ _objc_release
- _objc_retain_x20
Functions:
~ sub_1000014fc : 212 -> 396
~ sub_1000015d0 -> sub_100001688 : 1084 -> 980
~ sub_100001a0c -> sub_100001a5c : 752 -> 768
~ sub_100001d10 -> sub_100001d70 : 2636 -> 2352
~ sub_1000077f4 -> sub_100007738 : 2416 -> 2420
CStrings:
+ "Dropping malformed stream entry from pid %d"
+ "Dropping stream entry with unknown version from pid %d"
- "BUG IN LIBTRACE: Nope. Invalid stream object version"
- "entryData"
```
