## CalendarDaemon

> `/System/Library/PrivateFrameworks/CalendarDaemon.framework/CalendarDaemon`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

 1246.3.4.0.0
-  __TEXT.__text: 0x77ac0
-  __TEXT.__objc_methlist: 0x69a4
+  __TEXT.__text: 0x7815c
+  __TEXT.__objc_methlist: 0x69cc
   __TEXT.__cstring: 0x7520
   __TEXT.__const: 0x1a0
-  __TEXT.__oslogstring: 0x8ddb
-  __TEXT.__gcc_except_tab: 0x1bcc
+  __TEXT.__oslogstring: 0x8de5
+  __TEXT.__gcc_except_tab: 0x1c00
   __TEXT.__dlopen_cstrs: 0xc0
   __TEXT.__ustring: 0x4
-  __TEXT.__unwind_info: 0x1d50
+  __TEXT.__unwind_info: 0x1d78
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x2250
+  __DATA_CONST.__const: 0x22a0
   __DATA_CONST.__objc_classlist: 0x420
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x1c8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3558
+  __DATA_CONST.__objc_selrefs: 0x3588
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x2d0
   __DATA_CONST.__objc_arraydata: 0x350
   __DATA_CONST.__got: 0xa98
   __AUTH_CONST.__const: 0x8c0
   __AUTH_CONST.__cfstring: 0x7e60
-  __AUTH_CONST.__objc_const: 0xcec0
+  __AUTH_CONST.__objc_const: 0xcee0
   __AUTH_CONST.__objc_intobj: 0x498
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__auth_got: 0x1c98
   __AUTH.__objc_data: 0x8c0
   __AUTH.__data: 0xa50
-  __DATA.__objc_ivar: 0x868
+  __DATA.__objc_ivar: 0x86c
   __DATA.__data: 0x1728
   __DATA.__bss: 0x220
   __DATA.__common: 0x18

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 2354
-  Symbols:   5622
+  Functions: 2361
+  Symbols:   5635
   CStrings:  1819
 
Symbols:
+ -[CADSpotlightIndexer _isJunkOrMaybeJunkEvent:]
+ -[CADSpotlightIndexer _shouldPermitOrganizerWithEmail:phoneNumber:]
+ -[CADSpotlightIndexer _withOrganizerPermitCache:]
+ GCC_except_table113
+ GCC_except_table44
+ GCC_except_table46
+ GCC_except_table53
+ GCC_except_table55
+ GCC_except_table68
+ GCC_except_table99
+ _OBJC_IVAR_$_CADSpotlightIndexer._organizerPermitCache
+ ___41-[CADSpotlightIndexer _incrementalUpdate]_block_invoke
+ ___49-[CADSpotlightIndexer _continueReindexWithState:]_block_invoke
+ ___67-[CADSpotlightIndexer _shouldPermitOrganizerWithEmail:phoneNumber:]_block_invoke
+ ___99-[CADSpotlightIndexer reindexItemsWithIdentifiers:bundleID:protectionClass:acknowledgementHandler:]_block_invoke_2
+ ___block_descriptor_56_e8_32s40s48r_e344_v28?0i8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12^B20ls32l8r48l8s40l8
+ ___block_descriptor_64_e8_32s40s48s56s_e5_v8?0ls32l8s40l8s48l8s56l8
- GCC_except_table106
- GCC_except_table35
- GCC_except_table47
- GCC_except_table92
CStrings:
+ "Skip indexing event that is or could be junk"
- "Skip indexing event marked as junk"
```
