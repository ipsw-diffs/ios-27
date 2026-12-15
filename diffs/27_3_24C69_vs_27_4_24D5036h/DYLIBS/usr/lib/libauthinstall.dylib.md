## libauthinstall.dylib

> `/usr/lib/libauthinstall.dylib`

```diff

 1155.40.8.0.0
-  __TEXT.__text: 0xb9ae8
+  __TEXT.__text: 0xb9ee8
   __TEXT.__objc_methlist: 0x2a64
-  __TEXT.__cstring: 0x1ff7a
+  __TEXT.__cstring: 0x20029
   __TEXT.__const: 0x653c
-  __TEXT.__gcc_except_tab: 0x4630
+  __TEXT.__gcc_except_tab: 0x4670
   __TEXT.__dlopen_cstrs: 0x63
-  __TEXT.__oslogstring: 0x63da
+  __TEXT.__oslogstring: 0x648b
   __TEXT.__unwind_info: 0x2c88
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   - /usr/lib/updaters/libT200Updater.dylib
   Functions: 3809
   Symbols:   4989
-  CStrings:  4746
+  CStrings:  4749
 
Functions:
~ __ZN17ACFUDataContainer14copyDirectDataEjm : 1560 -> 2120
~ __ZN12ACFUFTABFile15copyFWRefByNameERKNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEjj : 1252 -> 1728
~ _SEUpdaterGetTags : 2212 -> 2200
CStrings:
+ "%s::%s: length out of range\n"
+ "%s::%s: requested range (offset %u length %u) is outside tag data (size %zu)\n"
+ "%s::%s: requested range (offset %u length %u) is outside tag size %u\n"
+ "HelsinkiRestore-58.3.1"
+ "VinylRestore-178~11667"
- "HelsinkiRestore-58.2.3.1"
- "VinylRestore-178~11477"
```
