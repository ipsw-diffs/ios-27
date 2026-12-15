## AddressBookLegacy

> `/System/Library/PrivateFrameworks/AddressBookLegacy.framework/AddressBookLegacy`

```diff

-12880.300.22.0.0
-  __TEXT.__text: 0x79440
+12880.400.1.0.0
+  __TEXT.__text: 0x79870
   __TEXT.__objc_methlist: 0x30f4
-  __TEXT.__const: 0x379
-  __TEXT.__cstring: 0x2729d
-  __TEXT.__oslogstring: 0x316e
+  __TEXT.__const: 0x381
+  __TEXT.__cstring: 0x2759f
+  __TEXT.__oslogstring: 0x32b2
   __TEXT.__gcc_except_tab: 0x644
   __TEXT.__dlopen_cstrs: 0xb8
   __TEXT.__ustring: 0x24c
-  __TEXT.__unwind_info: 0x1ad8
+  __TEXT.__unwind_info: 0x1ae0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_arraydata: 0x48
   __DATA_CONST.__got: 0x5e0
   __AUTH_CONST.__const: 0xf20
-  __AUTH_CONST.__cfstring: 0xdf20
+  __AUTH_CONST.__cfstring: 0xe020
   __AUTH_CONST.__objc_const: 0x4e40
   __AUTH_CONST.__objc_doubleobj: 0x60
   __AUTH_CONST.__objc_intobj: 0x120

   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  Functions: 2658
-  Symbols:   4483
-  CStrings:  2571
+  Functions: 2663
+  Symbols:   4481
+  CStrings:  2584
 
Symbols:
+ _ABCopyROWIDsForPeopleWithStorePrefixedGUIDs
- _OUTLINED_FUNCTION_18
- _OUTLINED_FUNCTION_19
- _OUTLINED_FUNCTION_20
CStrings:
+ "RepairedStorePrefixedGUIDs"
+ "_Bool _repairStorePrefixedGUIDs(ABAddressBookRef)"
+ "create temp table ABRepairedGUIDs as select ROWID as record_id, guid as old_guid, ab_generate_guid() as new_guid from ABPerson where guid like '%://%';"
+ "drop table if exists temp.ABRepairedGUIDs;"
+ "failed to begin store-prefixed guid repair (error %d)"
+ "failed to commit store-prefixed guid repair (error %d)"
+ "failed to repair %ld people with store-prefixed guids; marking repair as done so the database doctor is not relaunched for it"
+ "failed to update store-prefixed guids (error %d)"
+ "repaired %ld people with store-prefixed guids"
+ "select ROWID from ABPerson where guid like '%://%';"
+ "shouldRebuildSortKeysOOP = %@, shouldRebuildLinkDataOOP = %@, shouldRepairStorePrefixedGUIDsOOP = %@"
+ "store-prefixed guid repair database busy, retrying in %d seconds (attempt %d of %d)"
+ "update ABPerson set guid = (select new_guid from ABRepairedGUIDs where record_id = ABPerson.ROWID) where ROWID in (select record_id from ABRepairedGUIDs);"
+ "update LimitedAccess set guid = (select new_guid from ABRepairedGUIDs where old_guid = LimitedAccess.guid) where guid in (select old_guid from ABRepairedGUIDs);"
- "shouldRebuildSortKeysOOP = %@, shouldRebuildLinkDataOOP = %@"
```
