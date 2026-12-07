## IPConfiguration

> `/System/Library/SystemConfiguration/IPConfiguration.bundle/IPConfiguration`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__data`

```diff

 557.60.4.0.0
-  __TEXT.__text: 0x5cf5c
-  __TEXT.__auth_stubs: 0x10d0
+  __TEXT.__text: 0x5d1c0
+  __TEXT.__auth_stubs: 0x10f0
   __TEXT.__const: 0x318
-  __TEXT.__oslogstring: 0x6261
-  __TEXT.__cstring: 0x427b
-  __TEXT.__unwind_info: 0xc50
+  __TEXT.__oslogstring: 0x62c7
+  __TEXT.__cstring: 0x427d
+  __TEXT.__unwind_info: 0xc58
   __DATA_CONST.__const: 0x1db0
-  __DATA_CONST.__cfstring: 0x2b40
+  __DATA_CONST.__cfstring: 0x2b60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__auth_got: 0x868
+  __DATA_CONST.__auth_got: 0x878
   __DATA_CONST.__got: 0x3b0
   __DATA_CONST.__auth_ptr: 0xf8
   __DATA.__data: 0x118

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
-  Functions: 1030
-  Symbols:   494
-  CStrings:  1746
+  Functions: 1031
+  Symbols:   496
+  CStrings:  1749
 
Symbols:
+ _CFStringCreateWithSubstring
+ _CFStringFind
CStrings:
+ "%s: ignoring PvD ID '%@' that isn't a valid hostname"
+ "."
+ "Ignoring PvD ID '%@' that isn't a valid hostname"
```
