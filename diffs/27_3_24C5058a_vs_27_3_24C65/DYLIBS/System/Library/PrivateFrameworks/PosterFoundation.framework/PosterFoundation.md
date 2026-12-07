## PosterFoundation

> `/System/Library/PrivateFrameworks/PosterFoundation.framework/PosterFoundation`

```diff

 355.3.13.201.0
-  __TEXT.__text: 0x5f540
-  __TEXT.__objc_methlist: 0x3ad0
-  __TEXT.__const: 0x568
-  __TEXT.__cstring: 0x4bf9
-  __TEXT.__oslogstring: 0x4c21
-  __TEXT.__gcc_except_tab: 0xe58
+  __TEXT.__text: 0x61e50
+  __TEXT.__objc_methlist: 0x3b30
+  __TEXT.__const: 0x5e8
+  __TEXT.__cstring: 0x5229
+  __TEXT.__oslogstring: 0x4e41
+  __TEXT.__gcc_except_tab: 0xf0c
   __TEXT.__swift5_typeref: 0x44d
   __TEXT.__swift5_capture: 0x2b8
   __TEXT.__constg_swiftt: 0x164

   __TEXT.__swift_as_cont: 0x44
   __TEXT.__swift5_protos: 0x4
   __TEXT.__swift5_proto: 0x4
-  __TEXT.__unwind_info: 0x1928
+  __TEXT.__unwind_info: 0x1980
   __TEXT.__eh_frame: 0x838
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x1410
+  __DATA_CONST.__const: 0x1480
   __DATA_CONST.__objc_classlist: 0x1d8
   __DATA_CONST.__objc_catlist: 0x90
   __DATA_CONST.__objc_protolist: 0x110
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x22d0
+  __DATA_CONST.__objc_selrefs: 0x2338
   __DATA_CONST.__objc_protorefs: 0x40
   __DATA_CONST.__objc_superrefs: 0x190
-  __DATA_CONST.__objc_arraydata: 0x258
-  __DATA_CONST.__got: 0x610
-  __AUTH_CONST.__const: 0x1500
-  __AUTH_CONST.__cfstring: 0x4720
-  __AUTH_CONST.__objc_const: 0x93e0
-  __AUTH_CONST.__objc_arrayobj: 0x120
+  __DATA_CONST.__objc_arraydata: 0x270
+  __DATA_CONST.__got: 0x638
+  __AUTH_CONST.__const: 0x1520
+  __AUTH_CONST.__cfstring: 0x4c20
+  __AUTH_CONST.__objc_const: 0x9420
+  __AUTH_CONST.__objc_arrayobj: 0x138
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH_CONST.__auth_got: 0xd78
+  __AUTH_CONST.__auth_got: 0xdf8
   __AUTH.__objc_data: 0x628
   __AUTH.__data: 0x98
-  __DATA.__objc_ivar: 0x318
+  __DATA.__objc_ivar: 0x320
   __DATA.__data: 0xd60
-  __DATA.__bss: 0xe8
+  __DATA.__bss: 0xf8
   __DATA.__common: 0x30
   __DATA_DIRTY.__objc_data: 0xd70
   __DATA_DIRTY.__data: 0xa8

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 2197
-  Symbols:   3143
-  CStrings:  1054
+  Functions: 2229
+  Symbols:   3190
+  CStrings:  1103
 
Symbols:
+ +[PFPosterPath _reportSandboxExtensionRejection:code:reason:]
+ +[PFSandboxExtendedURL _canonicalSandboxExtensionPathForURL:error:]
+ -[PFPosterArchiveManifest initWithDataRepresentation:error:]
+ -[PFPosterArchiver _setExtractionBudget:]
+ -[PFPosterArchiver _unarchiveWithErrorReportingHandler:manifest:error:]
+ -[PFPosterPath _canonicalSandboxExtensionURLForURL:error:]
+ -[PFPosterPath _hostStorageExtensionURL]
+ -[PFPosterPath _sandboxExtensionRootURL]
+ -[PFPosterPath _sandboxExtensionURL]
+ GCC_except_table102
+ GCC_except_table47
+ _AAEntryACLBlobClear
+ _AAEntryXATBlobClear
+ _AAHeaderGetFieldUInt
+ _AAHeaderGetKeyIndex
+ _AAHeaderGetPayloadSize
+ _CFDataCreate
+ _CFSetAddValue
+ _CFSetContainsValue
+ _CFSetCreateMutable
+ _NSURLErrorKey
+ _NSURLFileResourceTypeRegular
+ _NSURLFileSizeKey
+ _OBJC_CLASS_$_NSCharacterSet
+ _OBJC_IVAR_$_PFPosterArchiver._extractionBudget
+ _OBJC_IVAR_$_PFSandboxExtendedURL._canonicalSandboxExtensionPath
+ _PFFileURLContainsOnlyFilesAndDirectories
+ _PFPosterArchiveManifestDictionaryWithData
+ _PFPosterArchiveManifestInvalidReason
+ _PFPosterArchiverDefaultExtractionBudget
+ _PFPosterArchiverExtractAppleArchiveData
+ _PFPosterArchiverExtractAppleArchiveStream
+ _PFPosterArchiverManifestMaximumSize
+ _PFPosterArchiverManifestSizeError
+ _PFRemoveItemAtURLRestoringOwnerAccess
+ _PFZipArchiveCopyDataToWriteDiskArchive
+ _SANDBOX_EXTENSION_CANONICAL
+ __PFFileURLContainsOnlyFilesAndDirectoriesError
+ __PFPosterArchiveManifestIsValidExtensionIdentifier.disallowedCharacters
+ __PFPosterArchiveManifestIsValidExtensionIdentifier.onceToken
+ __PFPosterArchiverExtractEntryMessageProc
+ __PFPosterArchiverExtractZip
+ __PFPosterArchiverExtractionContextAddDirectoryEntryPath
+ __PFPosterArchiverExtractionContextChargeEntry
+ __PFPosterArchiverExtractionContextError
+ __PFPosterArchiverExtractionContextRejectEntry
+ __PFPosterArchiverExtractionPathKeyCreate
+ __PFPosterArchiverUnsupportedArchiveError
+ ___71-[PFPosterArchiver _unarchiveWithErrorReportingHandler:manifest:error:]_block_invoke
+ ___71-[PFPosterArchiver _unarchiveWithErrorReportingHandler:manifest:error:]_block_invoke_2
+ ___PFPosterArchiverExtractAppleArchiveData_block_invoke
+ ____PFFileURLFirstEntryThatIsNotAFileOrDirectory_block_invoke
+ ____PFPosterArchiveManifestIsValidExtensionIdentifier_block_invoke
+ ___block_descriptor_40_e8_32bs_e19_B24?0"NSURL"8^16ls32l8
+ ___block_descriptor_48_e8_32s40r_e27_B24?0"NSURL"8"NSError"16lr40l8s32l8
+ ___block_descriptor_48_e8_32s40s_e19_B24?0"NSURL"8^16ls32l8s40l8
+ ___strlcpy_chk
+ _chmod
+ _fcntl
+ _fts_close
+ _fts_open
+ _fts_read
+ _kCFTypeSetCallBacks
+ _lstat
- GCC_except_table34
- GCC_except_table43
- GCC_except_table97
- _OUTLINED_FUNCTION_42
- _OUTLINED_FUNCTION_43
- _OUTLINED_FUNCTION_44
- _PFAppleArchiveDecompressStream
- _SANDBOX_EXTENSION_DEFAULT
- __Z15PFUnarchiverZipP5NSURLS0_
- __Z15PFUnarchiverZipP6NSDataP5NSURL
- __Z15PFUnarchiverZipPKvmP5NSURL
- __Z15PFUnarchiverZipPKvmP5NSURLm
- __Z15PFUnarchiverZipiP5NSURL
- __Z15PFUnarchiverZipiP5NSURLm
- ___57-[PFPosterArchiver _unarchiveWithHandler:manifest:error:]_block_invoke_2
- ___65-[PFPosterArchiver unarchivePathAppleArchiveData:manifest:error:]_block_invoke_2
- ___block_descriptor_40_e8_32s_e15_B16?0"NSURL"8ls32l8
CStrings:
+ "'%c'"
+ ".."
+ "/etc"
+ "/etc/"
+ "/private"
+ "/var"
+ "/var/"
+ "AppleArchive extraction failed: %{public}@"
+ "Archive contains an entry that isn't a file or directory, Unsupported archive: %{public}@"
+ "Archive entries add up to more than the total size limit of %llu bytes"
+ "Archive entries, at one per path component, are over the entry count limit of %llu"
+ "Archive entry of %llu bytes is over the entry size limit of %llu bytes"
+ "Archive entry of type %@ isn't a file or directory"
+ "Archive file entry has no data of its own"
+ "B24@?0@\"NSURL\"8^@16"
+ "Extraction failed (process %zd, close %d)"
+ "Failed to resolve URL with errno=%i."
+ "Manifest %@ is not a number"
+ "Manifest archiveVersion is missing, not a number or unsupported"
+ "Manifest configurationUUID is not a UUID string"
+ "Manifest extensionIdentifier is not a single path component"
+ "Manifest is not a dictionary"
+ "Manifest is too large, Unsupported archive: %{public}@"
+ "Manifest of %llu bytes is over the %llu byte limit"
+ "Manifest role is not a string"
+ "Sandbox extension path contains a symlink"
+ "Sandbox extension path could not be resolved"
+ "Sandbox extension path is not standardized"
+ "Sandbox extension path is outside its root"
+ "SandboxExtensionRejected: code=%lli URL=%{public}@ resolved=%{public}@ reason=%{public}@"
+ "SandboxExtensionRejected: code=%lli reason=%{public}@"
+ "URL contains a symlink."
+ "URL has a . or .. component."
+ "URL is not an absolute file URL."
+ "Unable to open the archive decoding stream"
+ "Unable to open the archive stream"
+ "Unable to open the decompression stream"
+ "Unable to open the extraction stream"
+ "Unable to remove placement URL %@: %{public}@"
+ "Unable to set F_SETNOSIGPIPE on the archive pipe: %{public}@"
+ "ZIP extraction failed"
+ "ZIP extraction failed: %{public}@"
+ "[%{public}@] no canonical path to issue sandbox extension for %{public}@"
+ "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789.-_"
+ "cannot extend access of %@ to %@ : %@ is a symlink"
+ "cannot extend access of %@ to %@ : failed to resolve %@"
+ "cannot extend access of %@ to %@ : failed to resolve %@ errno=%i"
+ "cannot extend access of %@ to %@ : failed to stat %@ errno=%i"
+ "cannot extend access of %@ to %@ outside of %@"
+ "cannot extend access of %@ to non-standardized %@"
- "B16@?0@\"NSURL\"8"
```
