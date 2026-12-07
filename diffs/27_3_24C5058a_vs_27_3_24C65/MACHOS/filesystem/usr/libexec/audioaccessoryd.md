## audioaccessoryd

> `/usr/libexec/audioaccessoryd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 42.6.0.0.0
-  __TEXT.__text: 0x2642ac
+  __TEXT.__text: 0x264a1c
   __TEXT.__auth_stubs: 0x3c80
-  __TEXT.__objc_stubs: 0x1f980
+  __TEXT.__objc_stubs: 0x1f9a0
   __TEXT.__objc_methlist: 0xec54
   __TEXT.__const: 0x4d60
   __TEXT.__gcc_except_tab: 0x5a7c
-  __TEXT.__cstring: 0x5a123
+  __TEXT.__cstring: 0x5a303
   __TEXT.__objc_classname: 0x11a3
   __TEXT.__objc_methname: 0x2dc05
   __TEXT.__objc_methtype: 0x43b9

   __TEXT.__swift_as_cont: 0xe8
   __TEXT.__swift5_protos: 0x14
   __TEXT.__swift5_mpenum: 0x14
-  __TEXT.__unwind_info: 0x7440
+  __TEXT.__unwind_info: 0x7450
   __TEXT.__eh_frame: 0x3008
   __DATA_CONST.__const: 0xcf80
-  __DATA_CONST.__cfstring: 0xbb40
+  __DATA_CONST.__cfstring: 0xbc20
   __DATA_CONST.__objc_classlist: 0x3e8
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x1a0

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 12219
+  Functions: 12227
   Symbols:   1711
-  CStrings:  16553
+  CStrings:  16568
 
CStrings:
+ "-Seed-mov"
+ "-[BTServicesDaemon _audioQualityShowBanner:title:deviceAddressString:messageKey:messageArgs:timeoutSeconds:]_block_invoke"
+ "-[BTServicesDaemon openRadarforAudioQuality]"
+ "1551854"
+ "815886"
+ "Bluetooth Audio Quality Feedback"
+ "CoreBluetooth - HFP Audio | iOS"
+ "Keywords"
+ "Performance"
+ "audioQuality - File Radar"
+ "audioQuality banner timeout"
+ "audioQuality user click, openradar"
+ "audioQuality user dismiss"
+ "audioQuality: banner action: %s, %{error}"
+ "audioQuality: banner error for device %@"
```
