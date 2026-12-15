## Diagnostics

> `/Applications/Diagnostics.app/Diagnostics`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__objc_classname`
- `__TEXT.__objc_methtype`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_acfuncs`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__auth_got`
- `__DATA.__objc_stublist`

```diff

-1374.60.29.0.0
-  __TEXT.__text: 0x215fa8
+1374.80.10.0.0
+  __TEXT.__text: 0x219238
   __TEXT.__auth_stubs: 0x5430
-  __TEXT.__objc_stubs: 0xb9e0
+  __TEXT.__objc_stubs: 0xb9c0
   __TEXT.__objc_methlist: 0x7724
-  __TEXT.__cstring: 0xbcee
-  __TEXT.__objc_methname: 0x14175
+  __TEXT.__cstring: 0xbd8e
+  __TEXT.__objc_methname: 0x14195
   __TEXT.__objc_classname: 0x334b
   __TEXT.__objc_methtype: 0x46c6
-  __TEXT.__const: 0x15a94
+  __TEXT.__const: 0x15b64
   __TEXT.__gcc_except_tab: 0xce8
-  __TEXT.__oslogstring: 0x5cc4
+  __TEXT.__oslogstring: 0x5c74
   __TEXT.__ustring: 0x64
-  __TEXT.__constg_swiftt: 0xa9ec
-  __TEXT.__swift5_typeref: 0xce34
+  __TEXT.__constg_swiftt: 0xaa50
+  __TEXT.__swift5_typeref: 0xd020
   __TEXT.__swift5_builtin: 0x320
-  __TEXT.__swift5_reflstr: 0x7d1f
-  __TEXT.__swift5_fieldmd: 0x6fd0
+  __TEXT.__swift5_reflstr: 0x7ddf
+  __TEXT.__swift5_fieldmd: 0x7018
   __TEXT.__swift5_assocty: 0x1060
   __TEXT.__swift5_proto: 0x96c
   __TEXT.__swift5_types: 0x724
-  __TEXT.__swift5_capture: 0x4eb0
-  __TEXT.__swift_as_entry: 0x304
-  __TEXT.__swift_as_ret: 0x2c8
-  __TEXT.__swift_as_cont: 0x690
+  __TEXT.__swift5_capture: 0x4f14
+  __TEXT.__swift_as_entry: 0x308
+  __TEXT.__swift_as_ret: 0x2cc
+  __TEXT.__swift_as_cont: 0x694
   __TEXT.__swift5_mpenum: 0x70
   __TEXT.__swift5_protos: 0x70
   __TEXT.__swift5_entry: 0x8
   __TEXT.__swift5_acfuncs: 0x17c
-  __TEXT.__unwind_info: 0x79a8
-  __TEXT.__eh_frame: 0x847c
-  __DATA_CONST.__const: 0x17ce9
+  __TEXT.__unwind_info: 0x7a50
+  __TEXT.__eh_frame: 0x857c
+  __DATA_CONST.__const: 0x17d71
   __DATA_CONST.__cfstring: 0x1ea0
   __DATA_CONST.__objc_classlist: 0x7a0
   __DATA_CONST.__objc_catlist: 0x20

   __DATA_CONST.__objc_arrayobj: 0x78
   __DATA_CONST.__objc_floatobj: 0x20
   __DATA_CONST.__auth_got: 0x2a28
-  __DATA_CONST.__got: 0x16a0
-  __DATA_CONST.__auth_ptr: 0x1c58
-  __DATA.__objc_const: 0x28e88
-  __DATA.__objc_selrefs: 0x3fe8
+  __DATA_CONST.__got: 0x16b0
+  __DATA_CONST.__auth_ptr: 0x1c68
+  __DATA.__objc_const: 0x290e8
+  __DATA.__objc_selrefs: 0x3ff0
   __DATA.__objc_ivar: 0x3c0
-  __DATA.__objc_data: 0xd0b8
-  __DATA.__data: 0xcd18
+  __DATA.__objc_data: 0xd0c8
+  __DATA.__data: 0xce08
   __DATA.__objc_stublist: 0x8
   __DATA.__bss: 0x11a88
   __DATA.__common: 0x4d0

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 11417
-  Symbols:   2458
-  CStrings:  5569
+  Functions: 11467
+  Symbols:   2460
+  CStrings:  5570
 
Symbols:
+ _$sScTss5NeverORszABRs_rlE11isCancelledSbvgZ
+ _$sScTss5NeverORszABRs_rlE5yieldyyYaFZ
+ _$sScTss5NeverORszABRs_rlE5yieldyyYaFZTu
+ _OBJC_CLASS_$_SBSUIDuoDisplaySceneSpecification
- _NSSelectorFromString
- _swift_dynamicCastMetatype
CStrings:
+ "SelfServiceFlowManager: Cancelling UI test because its presentation bounds changed"
+ "[SuiteManager] Unable to cancel running diagnostics, serial number is nil"
+ "[SuiteManager] Unable to obtain device for serial number %s, running diagnostics won't be canceled"
+ "_presentationContext"
- "Duo display scene role unavailable; cannot start the Duo display"
- "SBSUIAppleEventSceneSpecification"
- "SBSUIDuoDisplaySceneSpecification"
```
