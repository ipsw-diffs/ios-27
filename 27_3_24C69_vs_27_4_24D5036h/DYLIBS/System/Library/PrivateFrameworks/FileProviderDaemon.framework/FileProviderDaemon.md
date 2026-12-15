## FileProviderDaemon

> `/System/Library/PrivateFrameworks/FileProviderDaemon.framework/FileProviderDaemon`

```diff

-4838.60.56.0.0
-  __TEXT.__text: 0xaa8e24
-  __TEXT.__objc_methlist: 0x9c3c
-  __TEXT.__const: 0x2e6a0
-  __TEXT.__cstring: 0x50215
-  __TEXT.__oslogstring: 0x21cc2
-  __TEXT.__gcc_except_tab: 0xdac0
+4838.80.19.0.0
+  __TEXT.__text: 0xaad0d4
+  __TEXT.__objc_methlist: 0x9cc4
+  __TEXT.__const: 0x2e680
+  __TEXT.__cstring: 0x50315
+  __TEXT.__oslogstring: 0x21ee2
+  __TEXT.__gcc_except_tab: 0xdbd4
   __TEXT.__ustring: 0x180e
   __TEXT.__dlopen_cstrs: 0x114
-  __TEXT.__constg_swiftt: 0x14a38
-  __TEXT.__swift5_typeref: 0x14d8a
+  __TEXT.__constg_swiftt: 0x14a48
+  __TEXT.__swift5_typeref: 0x14d5a
   __TEXT.__swift5_builtin: 0x910
-  __TEXT.__swift5_reflstr: 0xfb4d
-  __TEXT.__swift5_fieldmd: 0xd328
+  __TEXT.__swift5_reflstr: 0xfb5d
+  __TEXT.__swift5_fieldmd: 0xd334
   __TEXT.__swift5_mpenum: 0x154
   __TEXT.__swift5_assocty: 0x29f0
-  __TEXT.__swift5_capture: 0x1ad24
+  __TEXT.__swift5_capture: 0x1ae98
   __TEXT.__swift5_proto: 0x1cc4
   __TEXT.__swift5_types: 0xc64
   __TEXT.__swift5_types2: 0x8

   __TEXT.__swift_as_ret: 0x188
   __TEXT.__swift_as_cont: 0x36c
   __TEXT.__swift5_protos: 0xbc
-  __TEXT.__unwind_info: 0x16e18
-  __TEXT.__eh_frame: 0x2d160
+  __TEXT.__unwind_info: 0x16e58
+  __TEXT.__eh_frame: 0x2d1a0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x4880
+  __DATA_CONST.__const: 0x48a8
   __DATA_CONST.__objc_classlist: 0x5c0
   __DATA_CONST.__objc_catlist: 0x58
-  __DATA_CONST.__objc_protolist: 0x2f8
+  __DATA_CONST.__objc_protolist: 0x308
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x64e0
-  __DATA_CONST.__objc_protorefs: 0x158
+  __DATA_CONST.__objc_selrefs: 0x6538
+  __DATA_CONST.__objc_protorefs: 0x160
   __DATA_CONST.__objc_superrefs: 0x2a8
   __DATA_CONST.__objc_arraydata: 0x140
   __DATA_CONST.__got: 0x1948
-  __AUTH_CONST.__const: 0x4cf98
-  __AUTH_CONST.__cfstring: 0x79a0
-  __AUTH_CONST.__objc_const: 0x28540
+  __AUTH_CONST.__const: 0x4d290
+  __AUTH_CONST.__cfstring: 0x79c0
+  __AUTH_CONST.__objc_const: 0x286d0
   __AUTH_CONST.__objc_arrayobj: 0x108
   __AUTH_CONST.__objc_intobj: 0x198
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__auth_got: 0x3188
   __AUTH.__objc_data: 0x1ca8
-  __AUTH.__data: 0x28a8
+  __AUTH.__data: 0x2898
   __DATA.__objc_ivar: 0xc18
-  __DATA.__data: 0x82a0
+  __DATA.__data: 0x82d0
   __DATA.__bss: 0x27290
   __DATA.__common: 0x21b
   __DATA_DIRTY.__objc_data: 0x34d0
-  __DATA_DIRTY.__data: 0x10ee0
+  __DATA_DIRTY.__data: 0x10eb0
   __DATA_DIRTY.__bss: 0x10198
   __DATA_DIRTY.__common: 0x900
   - /System/Library/Frameworks/Accounts.framework/Accounts

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 31921
-  Symbols:   12779
-  CStrings:  8375
+  Functions: 31967
+  Symbols:   12800
+  CStrings:  8387
 
Symbols:
+ -[FPDDomain fetchThumbnailServiceForItemWithFileHandle:request:completionHandler:]
+ -[FPDDomainDeadEndBackend fetchThumbnailServiceForItemWithFileHandle:request:completionHandler:]
+ -[FPDDomainExtensionBackend fetchThumbnailServiceForItemWithFileHandle:request:completionHandler:]
+ -[FPDExtensionManager domainForFileHandle:reason:]
+ -[FPDProvider newDomainFromNSDomain:rootURLs:volume:]
+ -[FPDProvider prepareRootURLs:nsDomain:createIfMissing:error:]
+ -[FPDProvider rootURLsForNSDomain:]
+ -[FPDProvider rootsComeFromClientSubpath:]
+ -[FPDXPCServicer startAccessingThumbnailServiceForItemWithFileHandle:handler:]
+ GCC_except_table412
+ GCC_except_table437
+ GCC_except_table444
+ GCC_except_table453
+ GCC_except_table457
+ GCC_except_table458
+ GCC_except_table459
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_FPXThumbnailService
+ __OBJC_$_PROTOCOL_METHOD_TYPES_FPXThumbnailService
+ __OBJC_$_PROTOCOL_REFS_FPXOperationService
+ __OBJC_LABEL_PROTOCOL_$_FPXThumbnailService
+ __OBJC_PROTOCOL_$_FPXThumbnailService
+ ___78-[FPDXPCServicer startAccessingThumbnailServiceForItemWithFileHandle:handler:]_block_invoke
+ ___block_descriptor_56_e8_32s40s48bs_e43_v24?0"<FPXThumbnailService>"8"NSError"16ls32l8s48l8s40l8
+ ___swift_closure_destructor.1627Tm
+ ___swift_closure_destructor.1769Tm
+ ___swift_closure_destructor.1789Tm
+ ___swift_closure_destructor.1796Tm
+ ___swift_closure_destructor.1812Tm
+ ___swift_closure_destructor.1994Tm
+ ___swift_closure_destructor.233Tm
+ ___swift_closure_destructor.237Tm
+ ___swift_closure_destructor.2554Tm
+ ___swift_closure_destructor.257Tm
+ ___swift_closure_destructor.260Tm
+ ___swift_closure_destructor.2727Tm
+ ___swift_closure_destructor.2861Tm
+ ___swift_closure_destructor.2974Tm
+ ___swift_closure_destructor.3111Tm
+ ___swift_closure_destructor.3118Tm
+ ___swift_closure_destructor.3128Tm
+ ___swift_closure_destructor.3131Tm
+ ___swift_closure_destructor.3205Tm
+ ___swift_closure_destructor.3236Tm
+ ___swift_closure_destructor.323Tm
+ ___swift_closure_destructor.3342Tm
+ ___swift_closure_destructor.338Tm
+ ___swift_closure_destructor.3480Tm
+ ___swift_closure_destructor.3510Tm
+ ___swift_closure_destructor.353Tm
+ ___swift_closure_destructor.3586Tm
+ ___swift_closure_destructor.3596Tm
+ ___swift_closure_destructor.3599Tm
+ ___swift_closure_destructor.3602Tm
+ ___swift_closure_destructor.3678Tm
+ ___swift_closure_destructor.3684Tm
+ ___swift_closure_destructor.3693Tm
+ ___swift_closure_destructor.383Tm
+ ___swift_closure_destructor.404Tm
+ ___swift_closure_destructor.407Tm
+ ___swift_closure_destructor.4224Tm
+ ___swift_closure_destructor.4268Tm
+ ___swift_closure_destructor.4274Tm
+ ___swift_closure_destructor.427Tm
+ ___swift_closure_destructor.436Tm
+ ___swift_closure_destructor.4386Tm
+ ___swift_closure_destructor.443Tm
+ ___swift_closure_destructor.446Tm
+ ___swift_closure_destructor.4599Tm
+ ___swift_closure_destructor.4602Tm
+ ___swift_closure_destructor.4606Tm
+ ___swift_closure_destructor.4690Tm
+ ___swift_closure_destructor.4716Tm
+ ___swift_closure_destructor.4755Tm
+ ___swift_closure_destructor.476Tm
+ ___swift_closure_destructor.4871Tm
+ ___swift_closure_destructor.4877Tm
+ ___swift_closure_destructor.487Tm
+ ___swift_closure_destructor.489Tm
+ ___swift_closure_destructor.5092Tm
+ ___swift_closure_destructor.512Tm
+ ___swift_closure_destructor.518Tm
+ ___swift_closure_destructor.527Tm
+ ___swift_closure_destructor.5280Tm
+ ___swift_closure_destructor.5553Tm
+ ___swift_closure_destructor.5585Tm
+ ___swift_closure_destructor.559Tm
+ ___swift_closure_destructor.571Tm
+ ___swift_closure_destructor.583Tm
+ ___swift_closure_destructor.5888Tm
+ ___swift_closure_destructor.589Tm
+ ___swift_closure_destructor.601Tm
+ ___swift_closure_destructor.6099Tm
+ ___swift_closure_destructor.621Tm
+ ___swift_closure_destructor.6402Tm
+ ___swift_closure_destructor.6416Tm
+ ___swift_closure_destructor.6622Tm
+ ___swift_closure_destructor.6629Tm
+ ___swift_closure_destructor.6654Tm
+ ___swift_closure_destructor.6774Tm
+ ___swift_closure_destructor.68Tm
+ ___swift_closure_destructor.694Tm
+ ___swift_closure_destructor.721Tm
+ ___swift_closure_destructor.749Tm
+ ___swift_closure_destructor.74Tm
+ ___swift_closure_destructor.764Tm
+ ___swift_closure_destructor.767Tm
+ ___swift_closure_destructor.83Tm
+ ___swift_closure_destructor.860Tm
+ ___swift_closure_destructor.880Tm
+ ___swift_closure_destructor.90Tm
+ ___swift_closure_destructor.924Tm
+ _flat unique So19FPXThumbnailService_p
+ _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCGG
+ _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCGGSgSDy_____AHGSg______pSgIegggg_ So28NSFileProviderItemIdentifiera s5ErrorP
+ _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCGGSgSDy_____AHGSg______pSgIegnng_ So28NSFileProviderItemIdentifiera s5ErrorP
+ _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCGGz_Xx
+ _symbolic SDy_____y__________GSaySo25NSFileProviderItemVersionCGG 18FileProviderDaemon6FPFSIDC AA9VFSItemIDO So06NSFileB14ItemIdentifiera
+ _symbolic Say_____y__________G_SaySo25NSFileProviderItemVersionCGtG 18FileProviderDaemon6FPFSIDC AA9VFSItemIDO So06NSFileB14ItemIdentifiera
+ _symbolic ______pSgSo7NSErrorCSgIeyByy_ So19FPXThumbnailServiceP
+ _symbolic ______pSg______pSgIeggg_ So19FPXThumbnailServiceP s5ErrorP
+ _symbolic _____y__________G_SaySo25NSFileProviderItemVersionCGt 18FileProviderDaemon6FPFSIDC AA9VFSItemIDO So06NSFileB14ItemIdentifiera
+ _symbolic _____y_____y__________GSaySo25NSFileProviderItemVersionCGG s18_DictionaryStorageC 18FileProviderDaemon6FPFSIDC AC9VFSItemIDO So06NSFileD14ItemIdentifiera
+ _symbolic _____y_____y__________G_SaySo25NSFileProviderItemVersionCGtG s23_ContiguousArrayStorageC 18FileProviderDaemon6FPFSIDC AC9VFSItemIDO So06NSFileE14ItemIdentifiera
- -[FPDXPCServicer startAccessingOperationServiceForItemAtURL:handler:]
- GCC_except_table415
- GCC_except_table443
- GCC_except_table447
- GCC_except_table456
- ___69-[FPDXPCServicer startAccessingOperationServiceForItemAtURL:handler:]_block_invoke
- ___swift_closure_destructor.114Tm
- ___swift_closure_destructor.1591Tm
- ___swift_closure_destructor.1733Tm
- ___swift_closure_destructor.1753Tm
- ___swift_closure_destructor.1760Tm
- ___swift_closure_destructor.176Tm
- ___swift_closure_destructor.1776Tm
- ___swift_closure_destructor.1958Tm
- ___swift_closure_destructor.234Tm
- ___swift_closure_destructor.238Tm
- ___swift_closure_destructor.2518Tm
- ___swift_closure_destructor.258Tm
- ___swift_closure_destructor.261Tm
- ___swift_closure_destructor.2825Tm
- ___swift_closure_destructor.2938Tm
- ___swift_closure_destructor.3075Tm
- ___swift_closure_destructor.3082Tm
- ___swift_closure_destructor.3092Tm
- ___swift_closure_destructor.3095Tm
- ___swift_closure_destructor.3169Tm
- ___swift_closure_destructor.317Tm
- ___swift_closure_destructor.3200Tm
- ___swift_closure_destructor.3306Tm
- ___swift_closure_destructor.332Tm
- ___swift_closure_destructor.3444Tm
- ___swift_closure_destructor.3474Tm
- ___swift_closure_destructor.347Tm
- ___swift_closure_destructor.3550Tm
- ___swift_closure_destructor.3560Tm
- ___swift_closure_destructor.3563Tm
- ___swift_closure_destructor.3566Tm
- ___swift_closure_destructor.3642Tm
- ___swift_closure_destructor.3648Tm
- ___swift_closure_destructor.3657Tm
- ___swift_closure_destructor.377Tm
- ___swift_closure_destructor.392Tm
- ___swift_closure_destructor.401Tm
- ___swift_closure_destructor.4143Tm
- ___swift_closure_destructor.4187Tm
- ___swift_closure_destructor.4193Tm
- ___swift_closure_destructor.428Tm
- ___swift_closure_destructor.4305Tm
- ___swift_closure_destructor.431Tm
- ___swift_closure_destructor.4518Tm
- ___swift_closure_destructor.4521Tm
- ___swift_closure_destructor.4525Tm
- ___swift_closure_destructor.4528Tm
- ___swift_closure_destructor.4635Tm
- ___swift_closure_destructor.464Tm
- ___swift_closure_destructor.4674Tm
- ___swift_closure_destructor.4790Tm
- ___swift_closure_destructor.4796Tm
- ___swift_closure_destructor.481Tm
- ___swift_closure_destructor.490Tm
- ___swift_closure_destructor.5011Tm
- ___swift_closure_destructor.513Tm
- ___swift_closure_destructor.5199Tm
- ___swift_closure_destructor.528Tm
- ___swift_closure_destructor.5472Tm
- ___swift_closure_destructor.5504Tm
- ___swift_closure_destructor.560Tm
- ___swift_closure_destructor.572Tm
- ___swift_closure_destructor.57Tm
- ___swift_closure_destructor.5807Tm
- ___swift_closure_destructor.590Tm
- ___swift_closure_destructor.6018Tm
- ___swift_closure_destructor.609Tm
- ___swift_closure_destructor.618Tm
- ___swift_closure_destructor.6321Tm
- ___swift_closure_destructor.6335Tm
- ___swift_closure_destructor.6541Tm
- ___swift_closure_destructor.6548Tm
- ___swift_closure_destructor.6573Tm
- ___swift_closure_destructor.657Tm
- ___swift_closure_destructor.6693Tm
- ___swift_closure_destructor.688Tm
- ___swift_closure_destructor.715Tm
- ___swift_closure_destructor.752Tm
- ___swift_closure_destructor.755Tm
- ___swift_closure_destructor.768Tm
- ___swift_closure_destructor.848Tm
- ___swift_closure_destructor.855Tm
- ___swift_closure_destructor.899Tm
- ___swift_closure_destructor.949Tm
- _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCSgGG
- _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCSgGGSgSDy_____AIGSg______pSgIegggg_ So28NSFileProviderItemIdentifiera s5ErrorP
- _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCSgGGSgSDy_____AIGSg______pSgIegnng_ So28NSFileProviderItemIdentifiera s5ErrorP
- _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCSgGGz_Xx
- _symbolic SDy_____y__________GSaySo25NSFileProviderItemVersionCSgGG 18FileProviderDaemon6FPFSIDC AA9VFSItemIDO So06NSFileB14ItemIdentifiera
- _symbolic SaySo25NSFileProviderItemVersionCSgG
- _symbolic Say_____y__________G_SaySo25NSFileProviderItemVersionCSgGtG 18FileProviderDaemon6FPFSIDC AA9VFSItemIDO So06NSFileB14ItemIdentifiera
- _symbolic _____ySo8FPItemIDCSaySo25NSFileProviderItemVersionCSgGG s18_DictionaryStorageC
- _symbolic _____ySo8FPItemIDCSayypGG s18_DictionaryStorageC
- _symbolic _____y__________G_SaySo25NSFileProviderItemVersionCSgGt 18FileProviderDaemon6FPFSIDC AA9VFSItemIDO So06NSFileB14ItemIdentifiera
- _symbolic _____y_____y__________GSaySo25NSFileProviderItemVersionCSgGG s18_DictionaryStorageC 18FileProviderDaemon6FPFSIDC AC9VFSItemIDO So06NSFileD14ItemIdentifiera
- _symbolic _____y_____y__________G_SaySo25NSFileProviderItemVersionCSgGtG s23_ContiguousArrayStorageC 18FileProviderDaemon6FPFSIDC AC9VFSItemIDO So06NSFileE14ItemIdentifiera
CStrings:
+ "-[FPDXPCServicer startAccessingThumbnailServiceForItemWithFileHandle:handler:]"
+ "-[FPDXPCServicer startAccessingThumbnailServiceForItemWithFileHandle:handler:]_block_invoke"
+ "[ERROR] Rejecting domain %{public}@: can't create its root: %@"
+ "[ERROR] Rejecting domain %{public}@: can't use its root: %@"
+ "[ERROR] Rejecting domain %{public}@: its path isn't valid inside the provider storage"
+ "[ERROR] failed to get the path of file descriptor %d: %@"
+ "failed to look up the item opened by %{public}s: %@"
+ "fileHandle"
+ "item %s isn't reconciled yet for %{public}s"
+ "itemID(of:at:requireProviderItemID:waitForPropagation:userRequest:fpfs:completionHandler:)"
+ "providerItemID(for:userRequest:vfsID:waitForPropagation:fpfs:connection:completionHandler:)"
+ "providerItemID(forItemOpenedAt:waitForPropagation:request:completionHandler:)"
+ "refusing to fetch thumbnails for %s, servicer is scoped to %s for %{public}s"
+ "refusing to fetch thumbnails for a malformed dictionary for %{public}s"
+ "v24@?0@\"<FPXThumbnailService>\"8@\"NSError\"16"
- "-[FPDXPCServicer startAccessingOperationServiceForItemAtURL:handler:]"
- "-[FPDXPCServicer startAccessingOperationServiceForItemAtURL:handler:]_block_invoke"
- "providerItemID(for:userRequest:vfsID:fpfs:connection:completionHandler:)"
```
