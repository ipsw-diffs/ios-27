## GenerationalStorage

> `/System/Library/PrivateFrameworks/GenerationalStorage.framework/GenerationalStorage`

```diff

-413.60.8.0.0
-  __TEXT.__text: 0x17134
-  __TEXT.__objc_methlist: 0xda4
-  __TEXT.__const: 0x140
-  __TEXT.__cstring: 0x129b
-  __TEXT.__oslogstring: 0x7f6
-  __TEXT.__gcc_except_tab: 0x51c
-  __TEXT.__unwind_info: 0x670
+413.80.9.0.0
+  __TEXT.__text: 0x1c718
+  __TEXT.__objc_methlist: 0xde4
+  __TEXT.__const: 0x158
+  __TEXT.__cstring: 0x17c5
+  __TEXT.__oslogstring: 0x823
+  __TEXT.__gcc_except_tab: 0x504
+  __TEXT.__unwind_info: 0x6e8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x688
+  __DATA_CONST.__const: 0x6b0
   __DATA_CONST.__objc_classlist: 0x58
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x938
+  __DATA_CONST.__objc_selrefs: 0x950
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_classrefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x50
-  __DATA_CONST.__objc_arraydata: 0x90
-  __DATA_CONST.__got: 0x190
+  __DATA_CONST.__objc_arraydata: 0x78
+  __DATA_CONST.__got: 0x198
   __AUTH_CONST.__const: 0x140
-  __AUTH_CONST.__cfstring: 0x1140
-  __AUTH_CONST.__objc_const: 0x1730
+  __AUTH_CONST.__cfstring: 0x1680
+  __AUTH_CONST.__objc_const: 0x1748
   __AUTH_CONST.__objc_intobj: 0x120
-  __AUTH_CONST.__objc_arrayobj: 0x90
-  __AUTH_CONST.__auth_got: 0x498
-  __DATA.__objc_ivar: 0xe4
-  __DATA.__bss: 0x19
+  __AUTH_CONST.__objc_arrayobj: 0x78
+  __AUTH_CONST.__auth_got: 0x548
+  __DATA.__objc_ivar: 0xe8
+  __DATA.__bss: 0x49
   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x370
   __DATA_DIRTY.__data: 0x3c8
-  __DATA_DIRTY.__bss: 0xb0
+  __DATA_DIRTY.__bss: 0x90
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Foundation
   - /System/Library/PrivateFrameworks/SymptomDiagnosticReporter.framework/SymptomDiagnosticReporter
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 462
-  Symbols:   885
-  CStrings:  234
+  Functions: 498
+  Symbols:   950
+  CStrings:  280
 
Symbols:
+ +[GSPermanentStorage invalidationQueue]
+ +[GSStagingPrefix invalidationQueue]
+ -[GSDaemonProxySync initWithTarget:]
+ -[GSStagingPrefix _currentPathWithComponents:]
+ -[GSStagingPrefix _currentPath]
+ -[GSStagingPrefix _currentSandboxHandle]
+ GCC_except_table12
+ GCC_except_table18
+ GCC_except_table30
+ GCC_except_table33
+ GCC_except_table35
+ GCC_except_table37
+ GCC_except_table39
+ GCC_except_table48
+ GCC_except_table52
+ _GSArchiveTreeAt
+ _GSCheckEntryName
+ _GSForsakeEntryAt
+ _GSLibraryOpenDatabaseDirectory
+ _GSLockDownDirectoryFD
+ _GSOpenOrMakeDirectoryAt
+ _GSRealPathForFD
+ _GSRelocateTreeAt
+ _GSRemoveContentsAt
+ _GSRemoveTreeAt
+ _GSRemoveTreeAtWithChunkStore
+ _GSRenameAt
+ _OBJC_IVAR_$_GSStagingPrefix._stateLock
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ __ArchiveItemAt
+ __GSCopyTreeAt
+ __GSFreeNames
+ __GSFullPathURL
+ __GSOpenEntryAt
+ __GSOpenParentDirectory
+ __GSOpenVerifiedDirectoryAt
+ __GSOpenWalkedEntryAt
+ __GSOriginalPermsDecode
+ __GSOriginalPermsEncode
+ __GSPrepareDirectoryForRemoval
+ __GSPushDirFrame
+ __GSReadDirectoryNames
+ __GSRemoveLeafAt
+ __GSReopenFrameAt
+ __GSVolumeSupportsClone
+ __GSWalkTreeAt
+ __OBJC_$_CLASS_METHODS_GSStagingPrefix
+ ___26+[GSDaemonProxySync proxy]_block_invoke
+ ___36+[GSStagingPrefix invalidationQueue]_block_invoke
+ ___39+[GSPermanentStorage invalidationQueue]_block_invoke
+ ___GSArchiveTreeAt_block_invoke
+ ____GSCopyTreeAt_block_invoke
+ ___block_descriptor_45_e8_32r_e99_B40?0i8r*12i20r^{stat=iSSQIIi{timespec=qq}{timespec=qq}{timespec=qq}{timespec=qq}qqiIIi[2q]}24^32lr32l8
+ ___block_descriptor_48_e8_32bs40r_e5_v8?0lr40l8s32l8
+ ___block_descriptor_68_e8_32r40r48r_e99_B40?0i8r*12i20r^{stat=iSSQIIi{timespec=qq}{timespec=qq}{timespec=qq}{timespec=qq}qqiIIi[2q]}24^32lr32l8r40l8r48l8
+ ___block_descriptor_76_e8_32r40r48r56r_e99_B40?0i8r*12i20r^{stat=iSSQIIi{timespec=qq}{timespec=qq}{timespec=qq}{timespec=qq}qqiIIi[2q]}24^32lr32l8r40l8r48l8r56l8
+ _acl_free
+ _acl_get_fd_np
+ _acl_init
+ _acl_set_fd_np
+ _fchown
+ _fchownat
+ _fclonefileat
+ _fcntl
+ _fcopyfile
+ _fstatat
+ _getattrlistbulk
+ _invalidationQueue.onceToken
+ _invalidationQueue.queue
+ _malloc_type_realloc
+ _mkdirat
+ _openat
+ _readlinkat
+ _renameatx_np
+ _sLiveNameBytes
+ _sLiveNames
+ _snprintf
+ _strdup
+ _strndup
+ _strnlen
+ _strsep
+ _symlinkat
+ _unlinkat
- -[GSStorageManager _pathsOfAdditionsInNamespace:underPath:error:]
- -[GSStorageManager deleteImportCookieDataForVolumeAtURL:]
- GCC_except_table13
- GCC_except_table22
- GCC_except_table32
- GCC_except_table40
- GCC_except_table42
- _GSCloneTree
- ___31-[GSStagingPrefix _invalidate:]_block_invoke_2
- ___33-[GSPermanentStorage _invalidate]_block_invoke_2
- ___57-[GSStorageManager deleteImportCookieDataForVolumeAtURL:]_block_invoke
- ___65-[GSStorageManager _pathsOfAdditionsInNamespace:underPath:error:]_block_invoke
- ___block_descriptor_40_e8_32r_e8_v12?0B8lr32l8
- ___block_descriptor_48_e8_32bs40r_e5_v8?0ls32l8r40l8
- ___block_descriptor_56_e8_32s40s48r_e32_v32?0"NSArray"816"NSError"24ls32l8r48l8s40l8
- __invalidate.invalidationQueue
- __invalidate.onceToken
- __invalidate:.invalidationQueue
- __invalidate:.onceToken
- _chflags
CStrings:
+ "\"%s\" changed while being relocated"
+ "\"%s\" changed while being renamed"
+ "\"%s\" changed while being walked"
+ "\"%s\" is nested too deeply"
+ "\"%s\" is not relative"
+ "\"%s\" is not the directory that was just created"
+ "\"%s\" is on a different device"
+ ".."
+ "?"
+ "B40@?0i8r*12i20r^{stat=iSSQIIi{timespec=qq}{timespec=qq}{timespec=qq}{timespec=qq}qqiIIi[2q]}24^@32"
+ "[ERROR] %s: too many retries\n; error %d (%s)"
+ "acl_init failed"
+ "cannot archive \"%s\": unsupported file type"
+ "cannot relocate \"%s\": unsupported file type"
+ "clonefile(\"%s\", \"%s\") failed"
+ "could not fully remove \"%s\": \"%s\" failed: %s"
+ "destination of \"%s\" changed while being copied"
+ "directory permissions did not stick"
+ "directory still carries an ACL"
+ "failed to clear the ACL"
+ "failed to copy \"%s\""
+ "failed to create \"%s\""
+ "failed to open \"%s\""
+ "failed to open directory \"%s\""
+ "failed to open parent of \"%s\""
+ "failed to read directory \"%s\""
+ "failed to read the directory"
+ "failed to unlink the shared entry \"%s\" from purgatory"
+ "fchmod failed"
+ "fchown failed"
+ "fchownat(\"%s\") failed"
+ "fcopyfile(\"%s\") failed"
+ "fstat failed"
+ "fstat failed on destination directory"
+ "fstat failed on directory"
+ "fstat failed on the library directory"
+ "fstat(\"%s\") failed"
+ "fstatat(\"%s\") failed"
+ "generation item \"%s\" changed while being archived"
+ "ino.%llu"
+ "ino.%llu.%d"
+ "invalid entry name \"%s\""
+ "mkdir(\"%s\") failed"
+ "mkdirat(\"%s\") failed"
+ "readlinkat(\"%s\") failed"
+ "rename(\"%s\", \"%s\") failed"
+ "strdup failed"
+ "symlinkat(\"%s\") failed"
- "3"
- "v12@?0B8"
```
