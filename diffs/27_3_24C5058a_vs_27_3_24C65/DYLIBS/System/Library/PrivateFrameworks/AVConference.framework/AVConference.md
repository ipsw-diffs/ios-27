## AVConference

> `/System/Library/PrivateFrameworks/AVConference.framework/AVConference`

```diff

 2265.5.2.0.0
-  __TEXT.__text: 0x7f9ae0
-  __TEXT.__objc_methlist: 0x3aeb0
+  __TEXT.__text: 0x7fa0c4
+  __TEXT.__objc_methlist: 0x3aed8
   __TEXT.__const: 0xcb80
-  __TEXT.__cstring: 0xa3b62
-  __TEXT.__oslogstring: 0x145956
-  __TEXT.__gcc_except_tab: 0x2ddc
+  __TEXT.__cstring: 0xa3bc4
+  __TEXT.__oslogstring: 0x1459ed
+  __TEXT.__gcc_except_tab: 0x2e00
   __TEXT.__ustring: 0x2d4
   __TEXT.__dlopen_cstrs: 0x56
-  __TEXT.__unwind_info: 0x12730
+  __TEXT.__unwind_info: 0x12750
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x78b0
+  __DATA_CONST.__const: 0x78d8
   __DATA_CONST.__objc_classlist: 0x14b0
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x508
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
-  __DATA_CONST.__objc_selrefs: 0x18fa8
+  __DATA_CONST.__objc_selrefs: 0x18fc0
   __DATA_CONST.__objc_protorefs: 0x48
   __DATA_CONST.__objc_superrefs: 0x1260
   __DATA_CONST.__objc_arraydata: 0x27d8

   - /usr/lib/libspindump.dylib
   - /usr/lib/libtailspin.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 35844
-  Symbols:   42384
-  CStrings:  34502
+  Functions: 35850
+  Symbols:   42391
+  CStrings:  34505
 
Symbols:
+ -[VCMediaStreamManager isStreamToken:ownedByClientPID:]
+ -[VCRemoteVideoManager isClientAuthorizedToInitializeWithArguments:auditToken:entitlementStatus:]
+ -[VCVideoCaptureServer sendMessageToCameraPreviewClients:arguments:]
+ GCC_except_table116
+ GCC_except_table173
+ GCC_except_table221
+ GCC_except_table237
+ GCC_except_table262
+ GCC_except_table271
+ GCC_except_table274
+ GCC_except_table277
+ GCC_except_table320
+ GCC_except_table67
+ ___48-[VCRemoteVideoManager registerBlocksForService]_block_invoke_5
+ ___55-[VCMediaStreamManager isStreamToken:ownedByClientPID:]_block_invoke
+ ___68-[VCVideoCaptureServer sendMessageToCameraPreviewClients:arguments:]_block_invoke
+ ___block_descriptor_40_e8_32o_e39_B64?0"NSDictionary"8{?=[8I]}16q48^56ls32l8
- GCC_except_table112
- GCC_except_table169
- GCC_except_table213
- GCC_except_table215
- GCC_except_table235
- GCC_except_table260
- GCC_except_table269
- GCC_except_table272
- GCC_except_table275
- GCC_except_table318
CStrings:
+ " [%s] %s:%d %@(%p) Public client does not own stream. streamToken=%ld clientPID=%d"
+ " [%s] %s:%d Public client does not own stream. streamToken=%ld clientPID=%d"
+ " [%s] %s:%d SwitchManager: Non-seed build - using master local switch: %08X"
+ "-[VCRemoteVideoManager isClientAuthorizedToInitializeWithArguments:auditToken:entitlementStatus:]"
+ "-[VCRemoteVideoManager registerBlocksForService]_block_invoke_5"
- " [%s] %s:%d SwitchManager: A/B testing turned off - using master local switch: %08X"
- "-[VCRemoteVideoManager registerBlocksForService]_block_invoke_4"
```
