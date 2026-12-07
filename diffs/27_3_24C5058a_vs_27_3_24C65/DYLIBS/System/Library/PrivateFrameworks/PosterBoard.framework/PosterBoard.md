## PosterBoard

> `/System/Library/PrivateFrameworks/PosterBoard.framework/PosterBoard`

```diff

 355.3.13.201.0
-  __TEXT.__text: 0x2ab66c
-  __TEXT.__objc_methlist: 0xf91c
+  __TEXT.__text: 0x2ab9d8
+  __TEXT.__objc_methlist: 0xf944
   __TEXT.__const: 0x8994
   __TEXT.__gcc_except_tab: 0x51e8
-  __TEXT.__cstring: 0x14e55
-  __TEXT.__oslogstring: 0x217fa
+  __TEXT.__cstring: 0x14e35
+  __TEXT.__oslogstring: 0x2183a
   __TEXT.__dlopen_cstrs: 0x2c6
   __TEXT.__ustring: 0xe
   __TEXT.__swift5_typeref: 0x98de

   __DATA_CONST.__objc_catlist: 0x108
   __DATA_CONST.__objc_protolist: 0x6f0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xa2b0
+  __DATA_CONST.__objc_selrefs: 0xa2a0
   __DATA_CONST.__objc_protorefs: 0x2e0
   __DATA_CONST.__objc_superrefs: 0x400
   __DATA_CONST.__objc_arraydata: 0x160
-  __DATA_CONST.__got: 0x1ee0
+  __DATA_CONST.__got: 0x1ee8
   __AUTH_CONST.__const: 0xb068
-  __AUTH_CONST.__cfstring: 0xc8c0
+  __AUTH_CONST.__cfstring: 0xc8a0
   __AUTH_CONST.__objc_const: 0x42bd8
   __AUTH_CONST.__objc_arrayobj: 0xc0
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_intobj: 0xa8
   __AUTH_CONST.__objc_dictobj: 0xa0
-  __AUTH_CONST.__auth_got: 0x2598
+  __AUTH_CONST.__auth_got: 0x25c8
   __AUTH.__objc_data: 0x40b8
   __AUTH.__data: 0x1260
   __DATA.__objc_ivar: 0x1128

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 12059
-  Symbols:   11572
-  CStrings:  4206
+  Functions: 12063
+  Symbols:   11581
+  CStrings:  4207
 
Symbols:
+ +[PBFPosterConfigurationStoreArchiver _unarchiveWithErrorReportingHandler:manifest:error:]
+ +[PBFPosterSnapshotManager _test_errorIsBenignNonCrash:]
+ +[PBFPosterSnapshotManager _test_errorIsSandboxExtensionRefusal:]
+ -[PBFPosterConfigurationStoreArchiveManifest initWithDataRepresentation:error:]
+ GCC_except_table103
+ GCC_except_table99
+ _PBFErrorIsSandboxExtensionRefusal
+ _PBFUnsupportedArchiveError
+ _PFFileURLContainsOnlyFilesAndDirectories
+ _PFPosterArchiveManifestDictionaryWithData
+ _PFPosterArchiveManifestInvalidReason
+ _PFPosterArchiverDefaultExtractionBudget
+ _PFPosterArchiverExtractAppleArchiveData
+ _PFPosterArchiverExtractAppleArchiveStream
+ _PFPosterArchiverManifestSizeError
+ _PFRemoveItemAtURLRestoringOwnerAccess
+ __OBJC_$_CLASS_METHODS_PBFPosterSnapshotManager
+ ___90+[PBFPosterConfigurationStoreArchiver _unarchiveWithErrorReportingHandler:manifest:error:]_block_invoke
+ ___block_descriptor_40_e8_32s_e19_B24?0"NSURL"8^16ls32l8
+ _kPFErrorDomain
- +[PBFPosterConfigurationStoreArchiver _unarchiveWithHandler:manifest:error:]
- GCC_except_table71
- GCC_except_table73
- GCC_except_table90
- GCC_except_table98
- _AAFileStreamOpenWithFD
- _OBJC_CLASS_$_NSPipe
- _PBFAppleArchiveDecompressStream
- ___76+[PBFPosterConfigurationStoreArchiver _unarchiveWithHandler:manifest:error:]_block_invoke
- ___93+[PBFPosterConfigurationStoreArchiver unarchiveConfigurationStoreArchiveData:manifest:error:]_block_invoke_2
- ___block_descriptor_40_e8_32s_e15_B16?0"NSURL"8ls32l8
CStrings:
+ "B24@?0@\"NSURL\"8^@16"
+ "Unable to remove extraction directory %@: %{public}@"
- "com.apple.PosterBoard.UnarchiveConfigurationStore"
```
