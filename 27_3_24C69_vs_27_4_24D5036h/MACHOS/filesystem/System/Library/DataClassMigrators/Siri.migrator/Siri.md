## Siri

> `/System/Library/DataClassMigrators/Siri.migrator/Siri`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`

```diff

-3610.19.4.11.1
-  __TEXT.__text: 0x44b0
-  __TEXT.__auth_stubs: 0x4b0
-  __TEXT.__objc_stubs: 0xc40
-  __TEXT.__objc_methlist: 0x20c
+3615.1.3.0.0
+  __TEXT.__text: 0x4850
+  __TEXT.__auth_stubs: 0x4e0
+  __TEXT.__objc_stubs: 0xd80
+  __TEXT.__objc_methlist: 0x22c
   __TEXT.__const: 0x34
-  __TEXT.__cstring: 0x997
-  __TEXT.__oslogstring: 0xe4c
+  __TEXT.__cstring: 0xa85
+  __TEXT.__oslogstring: 0xf14
   __TEXT.__objc_classname: 0xd
-  __TEXT.__objc_methname: 0xb99
+  __TEXT.__objc_methname: 0xd24
   __TEXT.__objc_methtype: 0x90
-  __TEXT.__unwind_info: 0xe8
+  __TEXT.__unwind_info: 0xf0
   __DATA_CONST.__const: 0x10
-  __DATA_CONST.__cfstring: 0x700
+  __DATA_CONST.__cfstring: 0x7c0
   __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_intobj: 0x48
-  __DATA_CONST.__auth_got: 0x260
-  __DATA_CONST.__got: 0x138
+  __DATA_CONST.__auth_got: 0x278
+  __DATA_CONST.__got: 0x148
   __DATA.__objc_const: 0x90
-  __DATA.__objc_selrefs: 0x338
+  __DATA.__objc_selrefs: 0x388
   __DATA.__objc_data: 0x50
   - /System/Library/Frameworks/Accounts.framework/Accounts
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 45
-  Symbols:   125
-  CStrings:  253
+  Functions: 48
+  Symbols:   130
+  CStrings:  273
 
Symbols:
+ _AFBuildVersion
+ _AFIsAffectedBy2026Incident
+ _AFPublicPreferencesSynchronize
+ _OBJC_CLASS_$_NSDate
+ _OBJC_CLASS_$_NSMutableDictionary
CStrings:
+ "%s No 3.0 data sharing answer. Setting Siri Classic."
+ "%s Not affected — does not apply."
+ "%s completion=%{public}@ disposition=0x%lx — already performed, or nothing on disk to migrate yet. Skipping."
+ "-[SiriMigrator performSiriAIDowngradeWithoutDataSharingV3IfNeeded]"
+ "Build Version"
+ "Date"
+ "SiriAIDowngradeWithoutDataSharingV3"
+ "SiriAIDowngradeWithoutDataSharingV3Completed"
+ "appendToSiriDataSharingOptInStatusHistory:previousOptInStatus:statusChangeSource:reason:"
+ "com.apple.gms.availability"
+ "com.apple.gms.enhancedSiri.wasEverAvailable"
+ "date"
+ "dictionary"
+ "markSiriAIDowngradeWithoutDataSharingV3Performed"
+ "performSiriAIDowngradeWithoutDataSharingV3IfNeeded"
+ "removeAppleIntelligenceFallback"
+ "removeObjectForKey:"
+ "setObject:forKeyedSubscript:"
+ "shouldEvaluateSiriAIDowngradeWithoutDataSharingV3ForDisposition:alreadyPerformed:"
+ "siriDataSharingOptInStatus"
```
