## SpotlightIndex

> `/System/Library/PrivateFrameworks/SpotlightIndex.framework/SpotlightIndex`

```diff

 2465.2.13.0.0
-  __TEXT.__text: 0x489d5c
+  __TEXT.__text: 0x48c050
   __TEXT.__objc_methlist: 0x404
   __TEXT.__const: 0xa5ea
-  __TEXT.__cstring: 0x2f77d
+  __TEXT.__cstring: 0x2f7cc
   __TEXT.__gcc_except_tab: 0x29c
-  __TEXT.__oslogstring: 0x1ea56
+  __TEXT.__oslogstring: 0x1ee42
   __TEXT.__ustring: 0x2aa
   __TEXT.__dof_mds: 0x29b
-  __TEXT.__unwind_info: 0x5bf0
+  __TEXT.__unwind_info: 0x5c20
   __TEXT.__eh_frame: 0x220
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x8aa0
+  __DATA_CONST.__const: 0x8ad0
   __DATA_CONST.__objc_classlist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x670

   __AUTH.__data: 0x18d8
   __DATA.__objc_ivar: 0x60
   __DATA.__data: 0xe98
-  __DATA.__bss: 0x4010
+  __DATA.__bss: 0x4000
   __DATA_DIRTY.__objc_data: 0xa0
   __DATA_DIRTY.__data: 0x4d8
   __DATA_DIRTY.__bss: 0x9cb8

   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 7794
-  Symbols:   10310
-  CStrings:  8133
+  Functions: 7806
+  Symbols:   10326
+  CStrings:  8156
 
Symbols:
+ GCC_except_table223
+ GCC_except_table230
+ GCC_except_table247
+ GCC_except_table3842
+ GCC_except_table3847
+ GCC_except_table505
+ GCC_except_table5090
+ GCC_except_table5093
+ GCC_except_table522
+ GCC_except_table6806
+ _SIQueryAddResultGeneratorFromGroups
+ _SIQueryDecorateMergedNode
+ __sdb_cache_check_fault
+ __tus_check_fault
+ __tus_protect
+ __tus_unprotect
+ __wrcache_arm_slot
+ __wrcache_free_page
+ _db_cache_call_with_entry
+ _db_cache_dealloc
+ _db_cache_protect_entry
+ _db_cache_unprotect_entry
+ _s_mprotect_registry
+ _s_mprotect_registry_capacity
+ _s_mprotect_registry_count
+ _s_mprotect_registry_lock
- GCC_except_table221
- GCC_except_table228
- GCC_except_table245
- GCC_except_table3830
- GCC_except_table3835
- GCC_except_table503
- GCC_except_table5078
- GCC_except_table5081
- GCC_except_table520
- GCC_except_table6794
CStrings:
+ "%s:%d: Dropped malformed or oversized generator groups"
+ "???"
+ "ARM"
+ "DISARM"
+ "FREE"
+ "NONE"
+ "PROTECT"
+ "Rejected generator member %@"
+ "SDB cache %p slot %d op[oldest+%d]: %{public}s dbp=%p"
+ "SDB cache %p slot %d: dbp=%p guarded=%d eligible=%d sz=%zu pgnum=0x%x"
+ "SIQueryAddResultGeneratorFromGroups"
+ "TUS kMDSTagUpdateSetPositionInfo guard fault: addr=%p base=%p size=%zu"
+ "TUS kMDSTagUpdateSetPositionTable guard fault: addr=%p base=%p size=%zu"
+ "TUS kMDSTagUpdateSetPostings guard fault: addr=%p base=%p size=%zu"
+ "TUS kMDSTagUpdateSetTerms (dataAllocator) guard fault: addr=%p slab=%p size=%zu"
+ "TUS kMDSTagUpdateSetTerms (termSlab) guard fault: addr=%p slab=%p size=%zu"
+ "UNPROTECT"
+ "Write cache %p: page lost mprotect eligibility after resize (new_ptr=%p, aligned=%d, dbp_sz=%d, page_sz=%zu)"
+ "Write cache %p: slot %d page %p armed for mprotect guard"
+ "Write cache %p: slot %d page %p freed (was guarded, sz=%zu)"
+ "Write cache %p: slot %d page changed from %p to %p after flush — clearing stale mprotect guard"
+ "mprotect failed: ptr=%p sz=%zu prot=%d errno=%d"
+ "mprotect guard fault at %p: could not acquire registry lock"
```
