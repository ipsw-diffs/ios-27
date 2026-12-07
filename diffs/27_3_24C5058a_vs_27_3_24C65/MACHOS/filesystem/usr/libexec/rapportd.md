## rapportd

> `/usr/libexec/rapportd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__objc_methname`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_acfuncs`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 751.300.71.0.0
-  __TEXT.__text: 0x1b1ce8
+  __TEXT.__text: 0x1b1d6c
   __TEXT.__auth_stubs: 0x3ac0
   __TEXT.__objc_stubs: 0x14720
   __TEXT.__objc_methlist: 0xae90
   __TEXT.__const: 0x6840
-  __TEXT.__cstring: 0x3f0d6
+  __TEXT.__cstring: 0x3f136
   __TEXT.__objc_classname: 0x11cf
   __TEXT.__objc_methtype: 0x4fa1
-  __TEXT.__gcc_except_tab: 0x2650
+  __TEXT.__gcc_except_tab: 0x265c
   __TEXT.__objc_methname: 0x1ee07
   __TEXT.__oslogstring: 0x3842
   __TEXT.__swift5_typeref: 0x1890

   __TEXT.__unwind_info: 0x5ef0
   __TEXT.__eh_frame: 0x51fc
   __DATA_CONST.__const: 0x8bf8
-  __DATA_CONST.__cfstring: 0xa720
+  __DATA_CONST.__cfstring: 0xa700
   __DATA_CONST.__objc_classlist: 0x3d8
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x1a0

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 9148
+  Functions: 9149
   Symbols:   1470
   CStrings:  12065
 
CStrings:
+ "### Multi-user device %@ claims the local account without an Owner proof; dropping the account\n"
+ "-[RPCompanionLinkDaemon registerForDaemonEvents]_block_invoke_5"
+ "resolveIdentityforSignature:data:flags:statedAccountAltDSID:"
+ "verifyIdentityProof:statedAccountAltDSID:"
- "-[RPCompanionLinkDaemon registerForDaemonEvents]_block_invoke_4"
- "_sigPD"
- "resolveIdentityforSignature:data:flags:accountaltDSID:"
- "verifyIdentityProof:accountAltDSID:"
```
