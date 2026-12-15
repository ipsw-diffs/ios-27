## TipsDaemon

> `/System/Library/PrivateFrameworks/TipsDaemon.framework/TipsDaemon`

```diff

-866.3.3.0.0
-  __TEXT.__text: 0xa47b4
-  __TEXT.__objc_methlist: 0x3a70
+866.4.2.0.0
+  __TEXT.__text: 0xa6ab8
+  __TEXT.__objc_methlist: 0x3b30
   __TEXT.__const: 0x3408
-  __TEXT.__oslogstring: 0x24c3
-  __TEXT.__cstring: 0x454c
-  __TEXT.__gcc_except_tab: 0x1484
+  __TEXT.__oslogstring: 0x2599
+  __TEXT.__cstring: 0x463c
+  __TEXT.__gcc_except_tab: 0x1608
   __TEXT.__swift5_typeref: 0x11d2
   __TEXT.__swift5_fieldmd: 0xa64
   __TEXT.__constg_swiftt: 0x1038

   __TEXT.__swift_as_ret: 0x20c
   __TEXT.__swift_as_cont: 0x43c
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x2e68
+  __TEXT.__unwind_info: 0x2ef0
   __TEXT.__eh_frame: 0x4e48
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x1f08
-  __DATA_CONST.__objc_classlist: 0x570
+  __DATA_CONST.__const: 0x2020
+  __DATA_CONST.__objc_classlist: 0x580
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x26e8
+  __DATA_CONST.__objc_selrefs: 0x27a0
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x1c0
   __DATA_CONST.__objc_arraydata: 0x78
-  __DATA_CONST.__got: 0xd18
+  __DATA_CONST.__got: 0xd38
   __AUTH_CONST.__const: 0x2968
-  __AUTH_CONST.__cfstring: 0x2b20
-  __AUTH_CONST.__objc_const: 0x84f0
+  __AUTH_CONST.__cfstring: 0x2c20
+  __AUTH_CONST.__objc_const: 0x8610
   __AUTH_CONST.__objc_intobj: 0x1c8
   __AUTH_CONST.__objc_arrayobj: 0xa8
-  __AUTH_CONST.__auth_got: 0x1250
-  __AUTH.__objc_data: 0x1430
+  __AUTH_CONST.__auth_got: 0x1260
+  __AUTH.__objc_data: 0x14d0
   __AUTH.__data: 0x140
   __DATA.__objc_ivar: 0x224
   __DATA.__data: 0x8d0
-  __DATA.__bss: 0x1d40
+  __DATA.__bss: 0x1d60
   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x3428
   __DATA_DIRTY.__data: 0x10b0

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3424
-  Symbols:   3537
-  CStrings:  829
+  Functions: 3459
+  Symbols:   3590
+  CStrings:  844
 
Symbols:
+ +[TPSCloudDeviceValidation homeViewDeviceInfoUsingDataSource:]
+ +[TPSRegulatoryImageInfoStore _createStoreDirectory]
+ +[TPSRegulatoryImageInfoStore _storeDirectoryURL]
+ +[TPSRegulatoryImageInfoStore loadImageInfos]
+ +[TPSRegulatoryImageInfoStore removeImageInfos]
+ +[TPSRegulatoryImageInfoStore saveImageInfos:]
+ +[TPSRegulatoryImageManager fetchAllDocumentsWithContentMapHash:documentsMap:deliveryInfoMap:standardELabelOnly:sessionIdentifier:completionHandler:]
+ +[TPSRegulatoryImageManager fetchMetaFromNetworkWithCompletion:]
+ +[TPSRegulatoryImageManager updateCachedStandardELabelInfos:]
+ +[TPSRegulatoryOnDemandFetcher _completeFetchGeneration:lightURL:darkURL:error:]
+ +[TPSRegulatoryOnDemandFetcher _errorWithCode:]
+ +[TPSRegulatoryOnDemandFetcher _fileURLInResults:interfaceStyle:]
+ +[TPSRegulatoryOnDemandFetcher _isCurrentFetchGeneration:]
+ +[TPSRegulatoryOnDemandFetcher _timeOutRequest:]
+ +[TPSRegulatoryOnDemandFetcher fetchLatestELabelURLsForCurrentDeviceWithTimeout:completion:]
+ +[TPSRegulatoryOnDemandFetcher initialize]
+ GCC_except_table25
+ GCC_except_table37
+ GCC_except_table49
+ GCC_except_table58
+ GCC_except_table60
+ GCC_except_table63
+ GCC_except_table68
+ _NSURLIsExcludedFromBackupKey
+ _OBJC_CLASS_$_NSKeyedArchiver
+ _OBJC_CLASS_$_TPSRegulatoryImageInfoStore
+ _OBJC_CLASS_$_TPSRegulatoryOnDemandFetcher
+ _OBJC_METACLASS_$_TPSRegulatoryImageInfoStore
+ _OBJC_METACLASS_$_TPSRegulatoryOnDemandFetcher
+ _TPSCloudDeviceIdentifierHomeView
+ __OBJC_$_CLASS_METHODS_TPSRegulatoryImageInfoStore
+ __OBJC_$_CLASS_METHODS_TPSRegulatoryOnDemandFetcher
+ __OBJC_CLASS_RO_$_TPSRegulatoryImageInfoStore
+ __OBJC_CLASS_RO_$_TPSRegulatoryOnDemandFetcher
+ __OBJC_METACLASS_RO_$_TPSRegulatoryImageInfoStore
+ __OBJC_METACLASS_RO_$_TPSRegulatoryOnDemandFetcher
+ ___149+[TPSRegulatoryImageManager fetchAllDocumentsWithContentMapHash:documentsMap:deliveryInfoMap:standardELabelOnly:sessionIdentifier:completionHandler:]_block_invoke
+ ___149+[TPSRegulatoryImageManager fetchAllDocumentsWithContentMapHash:documentsMap:deliveryInfoMap:standardELabelOnly:sessionIdentifier:completionHandler:]_block_invoke_2
+ ___149+[TPSRegulatoryImageManager fetchAllDocumentsWithContentMapHash:documentsMap:deliveryInfoMap:standardELabelOnly:sessionIdentifier:completionHandler:]_block_invoke_3
+ ___149+[TPSRegulatoryImageManager fetchAllDocumentsWithContentMapHash:documentsMap:deliveryInfoMap:standardELabelOnly:sessionIdentifier:completionHandler:]_block_invoke_4
+ ___45+[TPSRegulatoryImageInfoStore loadImageInfos]_block_invoke
+ ___48+[TPSRegulatoryOnDemandFetcher _timeOutRequest:]_block_invoke
+ ___58+[TPSRegulatoryOnDemandFetcher _isCurrentFetchGeneration:]_block_invoke
+ ___59+[TPSRegulatoryImageManager removeCachedRegulatoryMetadata]_block_invoke
+ ___61+[TPSRegulatoryImageManager updateCachedStandardELabelInfos:]_block_invoke
+ ___64+[TPSRegulatoryImageManager fetchMetaFromNetworkWithCompletion:]_block_invoke
+ ___64+[TPSRegulatoryImageManager fetchMetaFromNetworkWithCompletion:]_block_invoke_2
+ ___64+[TPSRegulatoryImageManager fetchMetaFromNetworkWithCompletion:]_block_invoke_3
+ ___80+[TPSRegulatoryOnDemandFetcher _completeFetchGeneration:lightURL:darkURL:error:]_block_invoke
+ ___92+[TPSRegulatoryOnDemandFetcher fetchLatestELabelURLsForCurrentDeviceWithTimeout:completion:]_block_invoke
+ ___92+[TPSRegulatoryOnDemandFetcher fetchLatestELabelURLsForCurrentDeviceWithTimeout:completion:]_block_invoke_2
+ ___92+[TPSRegulatoryOnDemandFetcher fetchLatestELabelURLsForCurrentDeviceWithTimeout:completion:]_block_invoke_3
+ ___92+[TPSRegulatoryOnDemandFetcher fetchLatestELabelURLsForCurrentDeviceWithTimeout:completion:]_block_invoke_4
+ ___92+[TPSRegulatoryOnDemandFetcher fetchLatestELabelURLsForCurrentDeviceWithTimeout:completion:]_block_invoke_5
+ ___block_descriptor_32_e49_B24?0"TPSRegulatoryImageInfo"8"NSDictionary"16l
+ ___block_descriptor_48_e8_32r_e29_v24?0"NSArray"8"NSError"16lr32l8
+ ___block_descriptor_48_e8_32r_e47_v44?08"NSData"16B24"NSString"28"NSError"36lr32l8
+ ___block_descriptor_48_e8_32r_e5_v8?0lr32l8
+ ___block_descriptor_48_e8_32r_e64_v40?0"NSDictionary"8"NSDictionary"16"NSString"24"NSError"32lr32l8
+ ___block_descriptor_56_e8_32r40r_e5_v8?0lr32l8r40l8
+ ___block_descriptor_57_e8_32s40bs_e47_v44?08"NSData"16B24"NSString"28"NSError"36ls32l8s40l8
+ ___block_descriptor_64_e8_32bs40r48r56r_e5_v8?0lr40l8s32l8r48l8r56l8
+ ___block_descriptor_64_e8_32s40s48r_e5_v8?0lr48l8s32l8s40l8
+ __fetchGeneration
+ __lastRequestID
+ __onDemandQueue
+ __pendingCompletions
+ __transaction
+ _dispatch_after
+ _objc_retain_x7
- +[TPSCloudDeviceValidation homeAccessoryDeviceInfoUsingDataSource:]
- +[TPSRegulatoryImageManager fetchAllDocumentsWithContentMapHash:documentsMap:deliveryInfoMap:completionHandler:]
- GCC_except_table22
- GCC_except_table36
- GCC_except_table46
- GCC_except_table54
- GCC_except_table62
- _TPSCloudDeviceIdentifierHomeAccessory
- ___112+[TPSRegulatoryImageManager fetchAllDocumentsWithContentMapHash:documentsMap:deliveryInfoMap:completionHandler:]_block_invoke
- ___112+[TPSRegulatoryImageManager fetchAllDocumentsWithContentMapHash:documentsMap:deliveryInfoMap:completionHandler:]_block_invoke_2
- ___112+[TPSRegulatoryImageManager fetchAllDocumentsWithContentMapHash:documentsMap:deliveryInfoMap:completionHandler:]_block_invoke_3
- ___112+[TPSRegulatoryImageManager fetchAllDocumentsWithContentMapHash:documentsMap:deliveryInfoMap:completionHandler:]_block_invoke_4
- ___53+[TPSRegulatoryImageManager fetchMetaWithCompletion:]_block_invoke
- ___53+[TPSRegulatoryImageManager fetchMetaWithCompletion:]_block_invoke_2
- ___53+[TPSRegulatoryImageManager fetchMetaWithCompletion:]_block_invoke_3
- ___block_descriptor_40_e47_v44?08"NSData"16B24"NSString"28"NSError"36l
- ___block_descriptor_48_e8_32bs_e47_v44?08"NSData"16B24"NSString"28"NSError"36ls32l8
CStrings:
+ "-%@"
+ "B24@?0@\"TPSRegulatoryImageInfo\"8@\"NSDictionary\"16"
+ "Failed to copy regulatory image %@: %@"
+ "Failed to create regulatory store directory: %@"
+ "Failed to load regulatory image infos: %@"
+ "Failed to save regulatory image infos: %@"
+ "Library/Application Support"
+ "Regulatory"
+ "Timed out fetching meta after %.0f seconds"
+ "apple-homeview"
+ "com.apple.tips.regulatory-on-demand"
+ "com.apple.tipsd.regulatory-on-demand"
+ "eLabelType != %@"
+ "regulatory-documents-on-demand"
+ "regulatory-image-%@-%@"
+ "regulatory-image-infos"
- "regulatory-image-%@"
```
