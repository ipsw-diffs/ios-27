## conversationd

> `/usr/libexec/conversationd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift5_acfuncs`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA.__objc_selrefs`

```diff

-127.1.0.0.0
-  __TEXT.__text: 0x24e668
-  __TEXT.__auth_stubs: 0x84f0
+129.2.0.0.0
+  __TEXT.__text: 0x24fa10
+  __TEXT.__auth_stubs: 0x8500
   __TEXT.__objc_stubs: 0x13a0
   __TEXT.__objc_methlist: 0x29c
-  __TEXT.__swift5_typeref: 0x5656
-  __TEXT.__const: 0xc1c0
-  __TEXT.__cstring: 0x2869
-  __TEXT.__swift5_capture: 0x1950
+  __TEXT.__swift5_typeref: 0x5650
+  __TEXT.__const: 0xc220
+  __TEXT.__cstring: 0x2829
+  __TEXT.__swift5_capture: 0x1964
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__swift_as_entry: 0x858
-  __TEXT.__swift_as_ret: 0xad0
-  __TEXT.__swift_as_cont: 0x13a4
-  __TEXT.__constg_swiftt: 0x488c
-  __TEXT.__swift5_reflstr: 0x3c83
-  __TEXT.__swift5_fieldmd: 0x37e4
-  __TEXT.__swift5_builtin: 0xb4
+  __TEXT.__swift_as_entry: 0x864
+  __TEXT.__swift_as_ret: 0xae0
+  __TEXT.__swift_as_cont: 0x13e0
+  __TEXT.__constg_swiftt: 0x4850
+  __TEXT.__swift5_reflstr: 0x3c93
+  __TEXT.__swift5_fieldmd: 0x37dc
+  __TEXT.__swift5_builtin: 0xa0
   __TEXT.__swift5_assocty: 0x538
   __TEXT.__swift5_proto: 0x5e8
   __TEXT.__swift5_types: 0x37c
-  __TEXT.__objc_classname: 0xd57
-  __TEXT.__objc_methname: 0x278b
+  __TEXT.__objc_classname: 0xd17
+  __TEXT.__objc_methname: 0x27db
   __TEXT.__objc_methtype: 0x54a
-  __TEXT.__oslogstring: 0xdfbc
-  __TEXT.__swift5_protos: 0xcc
+  __TEXT.__oslogstring: 0xe02c
+  __TEXT.__swift5_protos: 0xd0
   __TEXT.__swift5_acfuncs: 0x1a4
-  __TEXT.__swift5_mpenum: 0x44
-  __TEXT.__unwind_info: 0x69d8
-  __TEXT.__eh_frame: 0x15b64
-  __DATA_CONST.__const: 0x6bf8
-  __DATA_CONST.__objc_classlist: 0x210
+  __TEXT.__swift5_mpenum: 0x3c
+  __TEXT.__unwind_info: 0x6a70
+  __TEXT.__eh_frame: 0x15dd0
+  __DATA_CONST.__const: 0x6c60
+  __DATA_CONST.__objc_classlist: 0x208
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__auth_got: 0x4280
-  __DATA_CONST.__got: 0x1e60
-  __DATA_CONST.__auth_ptr: 0x4648
-  __DATA.__objc_const: 0x5658
+  __DATA_CONST.__auth_got: 0x4288
+  __DATA_CONST.__got: 0x1e68
+  __DATA_CONST.__auth_ptr: 0x4670
+  __DATA.__objc_const: 0x5538
   __DATA.__objc_selrefs: 0x648
-  __DATA.__objc_data: 0x8e8
-  __DATA.__data: 0xafe8
+  __DATA.__objc_data: 0x938
+  __DATA.__data: 0xaf18
   __DATA.__common: 0x290
-  __DATA.__bss: 0x9bc0
+  __DATA.__bss: 0x9b50
   - /AppleInternal/Library/Frameworks/AudioCapture.framework/AudioCapture
   - /System/Library/Frameworks/AVFAudio.framework/AVFAudio
   - /System/Library/Frameworks/AVRouting.framework/AVRouting

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 6079
-  Symbols:   3431
-  CStrings:  1694
+  Functions: 6084
+  Symbols:   3433
+  CStrings:  1693
 
Symbols:
+ _$s24ConversationIntelligence11TaskRunInfoV12clearBackoffyyF
+ _$s24ConversationIntelligence7MessageV15asXPCDictionary3XPC0E0VyF
+ _$s24ConversationIntelligence9RetryablePAAE13nextRetryDate10Foundation0F0VSgvpMV
- _$s24ConversationIntelligence7MessageV15asXPCDictionary20fileTransferCallback3XPC0E0Vy10Foundation3URLV_s5Int32Vtc_tF
CStrings:
+ "Artifact sweep failed; started %{public}s: %{public}@"
+ "Artifact sweep starting; last started %{public}s"
+ "Dropping segment %ld after acquire — session %{public}s already ended"
+ "Network error occurred, not retrying as limit of %ld reached. error: %@"
+ "Network error occurred, retry %ld / %ld, retryDelay: %s. error: %@"
+ "Network error occurred: %@"
+ "Skipping sweep; last started %{public}s"
+ "artifactStore"
+ "peerActorConnector"
- "Artifact sweep failed: %{public}@"
- "Artifact sweep starting; last ran %{public}s"
- "Audio file not accessible: "
- "Network error occured, not retrying as limit of %ld reached. error: %@"
- "Network error occured, retry %ld / %ld, retryDelay: %s. error: %@"
- "Network error occured: %@"
- "Skipping sweep; last ran %.*fs ago [%{public}s]"
- "_TtC10DaemonCoreP33_A31D49F62D140CC3BE09778FA9138D247Sweeper"
- "sinkMostRecent(stream:before:)"
- "sweeper"
```
