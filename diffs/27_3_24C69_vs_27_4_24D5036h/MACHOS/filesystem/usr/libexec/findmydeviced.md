## findmydeviced

> `/usr/libexec/findmydeviced`

### Sections with Same Size but Changed Content

- `__TEXT.__swift5_fieldmd`
- `__TEXT.__swift5_types`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_capture`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_acfuncs`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`

```diff

-482.32.9.13.7
-  __TEXT.__text: 0x56a81c
-  __TEXT.__auth_stubs: 0x50f0
-  __TEXT.__objc_stubs: 0x18c60
-  __TEXT.__objc_methlist: 0x10afc
-  __TEXT.__const: 0x49f86
-  __TEXT.__gcc_except_tab: 0x2870
-  __TEXT.__objc_methname: 0x20ab9
-  __TEXT.__oslogstring: 0x1fdd9
-  __TEXT.__cstring: 0xea7e
+482.32.9.13.8
+  __TEXT.__text: 0x56cf20
+  __TEXT.__auth_stubs: 0x5100
+  __TEXT.__objc_stubs: 0x18d80
+  __TEXT.__objc_methlist: 0x10bd4
+  __TEXT.__const: 0x49f96
+  __TEXT.__gcc_except_tab: 0x2880
+  __TEXT.__objc_methname: 0x20c19
+  __TEXT.__oslogstring: 0x20019
+  __TEXT.__cstring: 0xeace
   __TEXT.__objc_classname: 0x2da6
-  __TEXT.__objc_methtype: 0x408c
-  __TEXT.__swift5_typeref: 0x58a6
-  __TEXT.__constg_swiftt: 0x6884
+  __TEXT.__objc_methtype: 0x409c
+  __TEXT.__swift5_typeref: 0x58b0
+  __TEXT.__constg_swiftt: 0x688c
   __TEXT.__swift5_reflstr: 0x644e
   __TEXT.__swift5_fieldmd: 0x7e24
   __TEXT.__swift5_types: 0x960
-  __TEXT.__swift_as_entry: 0xf48
-  __TEXT.__swift_as_ret: 0x1774
-  __TEXT.__swift_as_cont: 0x25f4
+  __TEXT.__swift_as_entry: 0xf4c
+  __TEXT.__swift_as_ret: 0x1784
+  __TEXT.__swift_as_cont: 0x2614
   __TEXT.__swift5_proto: 0x1714
   __TEXT.__swift5_assocty: 0xe10
   __TEXT.__swift5_protos: 0x40

   __TEXT.__swift5_builtin: 0x244
   __TEXT.__swift5_mpenum: 0x160
   __TEXT.__swift5_acfuncs: 0x104
-  __TEXT.__unwind_info: 0x11880
-  __TEXT.__eh_frame: 0x2d734
-  __DATA_CONST.__const: 0x20120
-  __DATA_CONST.__cfstring: 0xb100
+  __TEXT.__unwind_info: 0x11a88
+  __TEXT.__eh_frame: 0x2d97c
+  __DATA_CONST.__const: 0x20140
+  __DATA_CONST.__cfstring: 0xb120
   __DATA_CONST.__objc_classlist: 0x958
   __DATA_CONST.__objc_catlist: 0x60
   __DATA_CONST.__objc_protolist: 0x2d0

   __DATA_CONST.__objc_floatobj: 0x30
   __DATA_CONST.__objc_dictobj: 0xc8
   __DATA_CONST.__linkguard: 0xe
-  __DATA_CONST.__auth_got: 0x2888
+  __DATA_CONST.__auth_got: 0x2890
   __DATA_CONST.__got: 0x1c48
   __DATA_CONST.__auth_ptr: 0x1fa0
-  __DATA.__objc_const: 0x1f648
-  __DATA.__objc_selrefs: 0x7250
-  __DATA.__objc_ivar: 0x1160
+  __DATA.__objc_const: 0x1f6a0
+  __DATA.__objc_selrefs: 0x72a8
+  __DATA.__objc_ivar: 0x1164
   __DATA.__objc_data: 0x58d0
-  __DATA.__data: 0xc8a8
+  __DATA.__data: 0xc8b8
   __DATA.__bss: 0x2ef70
   __DATA.__common: 0xbb8
   - /System/Library/Frameworks/Accounts.framework/Accounts

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 18066
-  Symbols:   2783
-  CStrings:  10681
+  Functions: 18102
+  Symbols:   2784
+  CStrings:  10708
 
Symbols:
+ _$sSTsE8contains5whereS2b7ElementQzKXE_tKF
CStrings:
+ "%@ Clearing financier name"
+ "%@ Financier name NVRAM write did not persist (requested length=%lu, stored length=%lu)"
+ "%@ PF locked but no financier name stored"
+ "%@ Stored financier name (length=%lu)"
+ "%@ handlePartnerFinanceLocked: locked without a financier name"
+ "%@ updateFinancierName: nameLength=%lu"
+ "%@ updateFinancierName: storing name while fmLockType=%ld; it is only returned while PFLock"
+ "%@:fm-financier"
+ "%s - stored financier name is empty, returning nil"
+ "-[FMDLocalActivationLockInfoNVRAMStore retrieveFinancierName]"
+ "DAEMON API - financierName"
+ "DAEMON API - updateFinancierName nameLength=%lu"
+ "Failed to delete stale declined preferences, error: %{public}@"
+ "T@\"NSString\",&,N,V_financierName"
+ "_clearFinancierNameUnlessPFLock"
+ "_financierName"
+ "_handlePartnerFinanceLocked:financierName:replacesName:"
+ "_storeFinancierName:"
+ "clearFinancierName"
+ "financierNameValue"
+ "financierNameWithCompletion:"
+ "handlePartnerFinanceLocked:financierName:"
+ "retrieveFinancierName"
+ "setFinancierName:"
+ "updateFinancierName:"
+ "updateFinancierName:completion:"
+ "v32@0:8B16@20B28"
```
