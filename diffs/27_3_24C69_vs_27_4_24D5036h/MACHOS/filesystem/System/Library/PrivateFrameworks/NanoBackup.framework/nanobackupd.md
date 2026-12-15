## nanobackupd

> `/System/Library/PrivateFrameworks/NanoBackup.framework/nanobackupd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-135.0.0.0.0
-  __TEXT.__text: 0x1bf04
+136.0.0.0.0
+  __TEXT.__text: 0x1bdd4
   __TEXT.__auth_stubs: 0x780
-  __TEXT.__objc_stubs: 0x34c0
+  __TEXT.__objc_stubs: 0x34a0
   __TEXT.__objc_methlist: 0x1914
   __TEXT.__const: 0xc0
   __TEXT.__gcc_except_tab: 0x2cc
-  __TEXT.__oslogstring: 0x1c0a
+  __TEXT.__oslogstring: 0x1bde
   __TEXT.__objc_methname: 0x45d3
   __TEXT.__cstring: 0x11bb
   __TEXT.__objc_classname: 0x245

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 603
+  Functions: 602
   Symbols:   241
-  CStrings:  1219
+  CStrings:  1218
 
Functions:
~ sub_100004018 : 156 -> 4
- sub_1000040b4
CStrings:
+ "Launching; \"NanoBackupDaemon-136\" \"18\""
- "Launching; \"NanoBackupDaemon-135\" \"2397\""
- "createInitialBackup finshed with error %@"
```
