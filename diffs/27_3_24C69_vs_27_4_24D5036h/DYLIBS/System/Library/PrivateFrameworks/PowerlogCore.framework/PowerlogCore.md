## PowerlogCore

> `/System/Library/PrivateFrameworks/PowerlogCore.framework/PowerlogCore`

```diff

-3486.62.1.0.0
-  __TEXT.__text: 0xeba98
+3486.80.16.0.0
+  __TEXT.__text: 0xebe54
   __TEXT.__objc_methlist: 0x98c8
-  __TEXT.__const: 0x1ca0
-  __TEXT.__cstring: 0x43ef5
-  __TEXT.__oslogstring: 0x93ca
+  __TEXT.__const: 0x1ca8
+  __TEXT.__cstring: 0x43f85
+  __TEXT.__oslogstring: 0x9593
   __TEXT.__gcc_except_tab: 0x2a58
-  __TEXT.__unwind_info: 0x31c0
+  __TEXT.__unwind_info: 0x31c8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5a68
+  __DATA_CONST.__objc_selrefs: 0x5a60
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x2d0
-  __DATA_CONST.__objc_arraydata: 0x46608
-  __DATA_CONST.__got: 0x7e8
+  __DATA_CONST.__objc_arraydata: 0x466e8
+  __DATA_CONST.__got: 0x7e0
   __AUTH_CONST.__const: 0x25c0
-  __AUTH_CONST.__cfstring: 0x6dc00
+  __AUTH_CONST.__cfstring: 0x6dcc0
   __AUTH_CONST.__objc_const: 0xaa60
   __AUTH_CONST.__weak_auth_got: 0x10
   __AUTH_CONST.__objc_intobj: 0x4ce0
   __AUTH_CONST.__objc_doubleobj: 0x14d0
   __AUTH_CONST.__objc_arrayobj: 0x1230
   __AUTH_CONST.__objc_dictobj: 0xff50
-  __AUTH_CONST.__auth_got: 0xe08
+  __AUTH_CONST.__auth_got: 0xe28
   __AUTH.__objc_data: 0x460
   __DATA.__objc_ivar: 0x7d4
   __DATA.__data: 0x4a0

   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libsystemstats.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 5023
-  Symbols:   7312
-  CStrings:  15416
+  Functions: 5029
+  Symbols:   7315
+  CStrings:  15429
 
Symbols:
+ _fchown
+ _geteuid
+ _getpwnam_r
+ _sysconf
- _NSFileOwnerAccountName
CStrings:
+ "Not applying requested ownership: fchown failed %{darwin.errno}d"
+ "Not applying requested ownership: fstat failed %{darwin.errno}d"
+ "Not applying requested ownership: open failed %{darwin.errno}d"
+ "Not applying requested ownership: passwd buffer allocation failed"
+ "Not applying requested ownership: unexpected file (mode 0%o links %u uid %u)"
+ "Not applying requested ownership: unknown user (rc %d)"
+ "RamRedundancyComparisons"
+ "RamRedundancyCorrected"
+ "RamRedundancyLastBank"
+ "RamRedundancyLastInfo"
+ "RamRedundancyLastOffset"
+ "RamRedundancyLastTimestamp"
+ "RamRedundancyUncorrectable"
+ "Received safe log file request from %d"
+ "Submission file not placed at destination '%{public}@': %{public}@"
+ "Submission file not placed at destination '%{public}@': requested owner not applied"
- "Error setting attr %@"
- "Not applying requested ownership: move to submission destination failed: %{public}@"
- "Received safe log file request from %d, %@"
```
