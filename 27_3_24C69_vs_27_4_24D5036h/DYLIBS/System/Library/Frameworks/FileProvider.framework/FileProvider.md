## FileProvider

> `/System/Library/Frameworks/FileProvider.framework/FileProvider`

```diff

-4838.60.56.0.0
-  __TEXT.__text: 0x12ed34
-  __TEXT.__objc_methlist: 0xead4
+4838.80.19.0.0
+  __TEXT.__text: 0x12f304
+  __TEXT.__objc_methlist: 0xeb1c
   __TEXT.__const: 0x88a
-  __TEXT.__cstring: 0x151ad
+  __TEXT.__cstring: 0x15201
   __TEXT.__gcc_except_tab: 0x8b68
-  __TEXT.__oslogstring: 0xe394
+  __TEXT.__oslogstring: 0xe3fa
   __TEXT.__dlopen_cstrs: 0x793
   __TEXT.__ustring: 0x2be
   __TEXT.__swift5_typeref: 0xb4

   __TEXT.__swift_as_entry: 0x4
   __TEXT.__swift_as_ret: 0x4
   __TEXT.__swift_as_cont: 0xc
-  __TEXT.__unwind_info: 0x59c8
+  __TEXT.__unwind_info: 0x59f0
   __TEXT.__eh_frame: 0xa0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __TEXT.__objc_methtype: 0x0
   __DATA_CONST.__const: 0x62b0
   __DATA_CONST.__objc_classlist: 0x698
-  __DATA_CONST.__objc_catlist: 0x88
-  __DATA_CONST.__objc_protolist: 0x2a8
+  __DATA_CONST.__objc_catlist: 0x90
+  __DATA_CONST.__objc_protolist: 0x2b0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7170
-  __DATA_CONST.__objc_protorefs: 0x158
+  __DATA_CONST.__objc_selrefs: 0x71a0
+  __DATA_CONST.__objc_protorefs: 0x160
   __DATA_CONST.__objc_superrefs: 0x550
   __DATA_CONST.__objc_arraydata: 0xab0
   __DATA_CONST.__got: 0xb20
-  __AUTH_CONST.__const: 0x1de8
+  __AUTH_CONST.__const: 0x1e08
   __AUTH_CONST.__cfstring: 0x11820
-  __AUTH_CONST.__objc_const: 0x25158
+  __AUTH_CONST.__objc_const: 0x25218
   __AUTH_CONST.__objc_intobj: 0x120
   __AUTH_CONST.__objc_arrayobj: 0x198
   __AUTH_CONST.__auth_got: 0xeb0
   __AUTH.__objc_data: 0x1a90
   __AUTH.__data: 0x10
-  __DATA.__objc_ivar: 0x10dc
-  __DATA.__data: 0x23f0
-  __DATA.__bss: 0xc60
+  __DATA.__objc_ivar: 0x10e0
+  __DATA.__data: 0x2450
+  __DATA.__bss: 0xc80
   __DATA.__common: 0x39
   __DATA_DIRTY.__objc_data: 0x2760
   __DATA_DIRTY.__data: 0x1

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
-  Functions: 7501
-  Symbols:   11258
-  CStrings:  4088
+  Functions: 7512
+  Symbols:   11280
+  CStrings:  4091
 
Symbols:
+ -[FPFetchRegularItemThumbnailsOperation initWithDictionary:desiredSizeToScale:itemManager:thumbnailServicer:]
+ -[FPFetchThumbnailsOperation initWithItem:versions:desiredSize:screenScale:itemManager:thumbnailServicer:]
+ -[FPItemManager thumbnailsFetchOperationForItem:withVersions:withSize:scale:thumbnailServicer:]
+ -[NSFileHandle(FPAdditions) fp_URLWithError:]
+ -[NSFileHandle(FPAdditions) fp_isOpenForReading]
+ -[NSFileProviderDomain volumeURLAtInitialization]
+ -[NSString(FPAdditions) fp_pathResolvingDotComponents]
+ GCC_except_table108
+ GCC_except_table92
+ _FPPrecheckTCCWriteAccess
+ _FPXSetThumbnailServiceOnXPCInterface
+ _FPXThumbnailServiceXPCInterface
+ _FPXThumbnailServiceXPCInterface.interface
+ _FPXThumbnailServiceXPCInterface.once
+ _OBJC_IVAR_$_NSFileProviderDomain._volumeURLAtInitialization
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSFileHandle_$_FPAdditions
+ __OBJC_$_CATEGORY_NSFileHandle_$_FPAdditions
+ __OBJC_$_PROP_LIST_NSFileHandle_$_FPAdditions
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_FPXThumbnailService
+ __OBJC_$_PROTOCOL_METHOD_TYPES_FPXThumbnailService
+ __OBJC_$_PROTOCOL_REFS_FPXOperationService
+ __OBJC_LABEL_PROTOCOL_$_FPXThumbnailService
+ __OBJC_PROTOCOL_$_FPXThumbnailService
+ __OBJC_PROTOCOL_REFERENCE_$_FPXThumbnailService
+ ___FPXThumbnailServiceXPCInterface_block_invoke
+ ___block_descriptor_40_e8_32s_e40_v16?0"FPService<FPXThumbnailService>"8ls32l8
+ ___block_descriptor_72_e8_32s40s48s56s64s_e83_v40?0"<FPXThumbnailService>"8"<FPDLifetimeServicing>"16"NSString"24"NSError"32ls32l8s40l8s48l8s56l8s64l8
+ _fpfs_fast_fgetpath
+ _fpfs_is_seed_build.is_seed_build
- -[FPFetchRegularItemThumbnailsOperation initWithDictionary:desiredSizeToScale:itemManager:operationServicer:]
- -[FPFetchThumbnailsOperation initWithItem:versions:desiredSize:screenScale:itemManager:operationServicer:]
- -[FPItemManager thumbnailsFetchOperationForItem:withVersions:withSize:scale:operationServicer:]
- GCC_except_table91
- ___37-[FPListRemoteVersionsOperation main]_block_invoke_3
- ___block_descriptor_40_e8_32s_e40_v16?0"FPService<FPXOperationService>"8ls32l8
- ___block_descriptor_72_e8_32s40s48s56s64s_e109_v48?0"<FPXOperationService>"8"NSXPCListenerEndpoint"16"<FPDLifetimeServicing>"24"NSString"32"NSError"40ls32l8s40l8s48l8s56l8s64l8
CStrings:
+ "4838.80.19"
+ "[ERROR] can't get a thumbnail service for %@: %@"
+ "[ERROR] can't open %@ to fetch thumbnails: %{errno}d"
+ "v16@?0@\"FPService<FPXThumbnailService>\"8"
+ "v40@?0@\"<FPXThumbnailService>\"8@\"<FPDLifetimeServicing>\"16@\"NSString\"24@\"NSError\"32"
- "4838.60.56"
- "v16@?0@\"FPService<FPXOperationService>\"8"
```
