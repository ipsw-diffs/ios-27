## AppleConvergedFirmwareUpdater

> `/System/Library/PrivateFrameworks/AppleConvergedFirmwareUpdater.framework/AppleConvergedFirmwareUpdater`

```diff

-468.0.0.0.0
-  __TEXT.__text: 0x4bfa0
-  __TEXT.__const: 0xe582
-  __TEXT.__gcc_except_tab: 0x2ef8
-  __TEXT.__cstring: 0x90ff
-  __TEXT.__oslogstring: 0x7526
+470.0.0.0.0
+  __TEXT.__text: 0x4c3ac
+  __TEXT.__const: 0xe572
+  __TEXT.__gcc_except_tab: 0x2f34
+  __TEXT.__cstring: 0x91b0
+  __TEXT.__oslogstring: 0x75d7
   __TEXT.__unwind_info: 0x1080
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   - /usr/lib/libobjc.A.dylib
   Functions: 1347
   Symbols:   1879
-  CStrings:  1011
+  CStrings:  1014
 
Functions:
~ __ZN17ACFUDataContainer14copyDirectDataEjm : 1560 -> 2120
~ __ZN12ACFUFTABFile15copyFWRefByNameERKNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEjj : 1252 -> 1728
~ __ZN18ACFUACIPCTransport18processReadCommandEPP12IOACIPCClassPK18acipcBoot_CmdMsg_t : 4624 -> 4612
~ __ZN18ACFUACIPCTransport19processWriteCommandEPP12IOACIPCClassPK18acipcBoot_CmdMsg_t : 3080 -> 3092
CStrings:
+ "%s::%s: length out of range\n"
+ "%s::%s: requested range (offset %u length %u) is outside tag data (size %zu)\n"
+ "%s::%s: requested range (offset %u length %u) is outside tag size %u\n"
```
