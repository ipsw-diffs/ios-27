## ESDaemonSupport

> `/System/Library/PrivateFrameworks/ExchangeSync.framework/Frameworks/ESDaemonSupport.framework/ESDaemonSupport`

```diff

-2079.200.41.0.0
-  __TEXT.__text: 0x212c4
-  __TEXT.__objc_methlist: 0x14ec
-  __TEXT.__const: 0xc0
-  __TEXT.__oslogstring: 0x34c8
-  __TEXT.__cstring: 0x10ff
+2079.400.11.0.0
+  __TEXT.__text: 0x221dc
+  __TEXT.__objc_methlist: 0x1524
+  __TEXT.__const: 0xd8
+  __TEXT.__oslogstring: 0x388f
+  __TEXT.__cstring: 0x1124
   __TEXT.__gcc_except_tab: 0x620
-  __TEXT.__unwind_info: 0x6a0
+  __TEXT.__unwind_info: 0x6a8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x6c8
+  __DATA_CONST.__const: 0x6f0
   __DATA_CONST.__objc_classlist: 0x98
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1278
+  __DATA_CONST.__objc_selrefs: 0x1308
   __DATA_CONST.__objc_superrefs: 0x88
-  __DATA_CONST.__got: 0x758
+  __DATA_CONST.__got: 0x760
   __AUTH_CONST.__const: 0x1a0
-  __AUTH_CONST.__cfstring: 0xaa0
+  __AUTH_CONST.__cfstring: 0xac0
   __AUTH_CONST.__objc_const: 0x2a90
   __AUTH_CONST.__objc_intobj: 0x30
   __AUTH_CONST.__auth_got: 0x0

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 583
-  Symbols:   1303
-  CStrings:  338
+  Functions: 589
+  Symbols:   1311
+  CStrings:  348
 
Symbols:
+ +[ESDAgentManager _isExchangeContainerType:useContactsFramework:]
+ +[ESDAgentManager _orphanedExchangeContactsAccountIdsWithContainerTypes:duplicateAccountIds:liveAccountIds:useContactsFramework:]
+ -[ESDAgentManager _allExchangeAccountIds]
+ -[ESDAgentManager _clearOrphanedExchangeContactsAccounts]
+ -[ESDAgentManager containerProviderWithDBHelper:]
+ GCC_except_table35
+ GCC_except_table43
+ GCC_except_table52
+ GCC_except_table75
+ _OBJC_CLASS_$_DAContainerProvider
+ ___129+[ESDAgentManager _orphanedExchangeContactsAccountIdsWithContainerTypes:duplicateAccountIds:liveAccountIds:useContactsFramework:]_block_invoke
+ ___block_descriptor_57_e8_32s40s48s_e34_v32?0"NSString"8"NSArray"16^B24ls32l8s40l8s48l8
- GCC_except_table34
- GCC_except_table37
- GCC_except_table46
- GCC_except_table69
CStrings:
+ ","
+ "ClearOrphanStores : ACCOUNTDCOERROR Removing Exchange contacts account %{public}@ with container types %{public}@, as its account id isn't one of the account ids I know about"
+ "ClearOrphanStores : Couldn't fetch accounts of type %{public}@: %{public}@ %ld"
+ "ClearOrphanStores : Exchange contacts orphan cleanup: %lu live accounts, %lu contacts accounts, %lu orphaned, %lu clients unregistered, %lu removed, %lu failed"
+ "ClearOrphanStores : Failed to save the AddressBook database after removing Exchange contacts accounts"
+ "ClearOrphanStores : Not removing Exchange contacts account %{public}@: account exists %d, error %{public}@ %ld"
+ "ClearOrphanStores : Skipping Exchange contacts orphan cleanup, because EAS contacts doesn't support the Contacts framework yet"
+ "ClearOrphanStores : Skipping Exchange contacts orphan cleanup, because fetching Exchange accounts failed"
+ "ClearOrphanStores : Skipping Exchange contacts orphan cleanup, because the AddressBook database didn't open"
+ "v32@?0@\"NSString\"8@\"NSArray\"16^B24"
```
