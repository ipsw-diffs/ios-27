## tccd

> `/System/Library/PrivateFrameworks/TCC.framework/Support/tccd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`

```diff

-925.0.12.0.2
-  __TEXT.__text: 0x983fc
-  __TEXT.__auth_stubs: 0x1690
-  __TEXT.__objc_stubs: 0xc500
-  __TEXT.__objc_methlist: 0x5b94
-  __TEXT.__cstring: 0x1598f
+926.0.2.0.0
+  __TEXT.__text: 0x9929c
+  __TEXT.__auth_stubs: 0x16b0
+  __TEXT.__objc_stubs: 0xc680
+  __TEXT.__objc_methlist: 0x5c8c
+  __TEXT.__cstring: 0x15b65
   __TEXT.__const: 0x738
-  __TEXT.__gcc_except_tab: 0x3654
-  __TEXT.__objc_methname: 0x14a93
-  __TEXT.__oslogstring: 0x1193b
-  __TEXT.__objc_classname: 0x725
-  __TEXT.__objc_methtype: 0x2460
+  __TEXT.__gcc_except_tab: 0x36f4
+  __TEXT.__objc_methname: 0x14e15
+  __TEXT.__oslogstring: 0x11b99
+  __TEXT.__objc_classname: 0x740
+  __TEXT.__objc_methtype: 0x2504
   __TEXT.__dlopen_cstrs: 0xd9
-  __TEXT.__unwind_info: 0x1c58
-  __DATA_CONST.__const: 0x2aa8
-  __DATA_CONST.__cfstring: 0x9ca0
-  __DATA_CONST.__objc_classlist: 0x208
+  __TEXT.__unwind_info: 0x1c88
+  __DATA_CONST.__const: 0x2ae8
+  __DATA_CONST.__cfstring: 0x9d20
+  __DATA_CONST.__objc_classlist: 0x210
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x88
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x1a8
+  __DATA_CONST.__objc_superrefs: 0x1b8
   __DATA_CONST.__objc_intobj: 0x690
   __DATA_CONST.__objc_doubleobj: 0x10
-  __DATA_CONST.__objc_arraydata: 0x1918
+  __DATA_CONST.__objc_arraydata: 0x1910
   __DATA_CONST.__objc_arrayobj: 0x150
   __DATA_CONST.__objc_dictobj: 0xfc8
-  __DATA_CONST.__auth_got: 0xb58
+  __DATA_CONST.__auth_got: 0xb68
   __DATA_CONST.__got: 0x510
   __DATA_CONST.__auth_ptr: 0x38
-  __DATA.__objc_const: 0xade0
-  __DATA.__objc_selrefs: 0x3af0
-  __DATA.__objc_ivar: 0x7e4
-  __DATA.__objc_data: 0x1450
-  __DATA.__data: 0x740
-  __DATA.__bss: 0x469
+  __DATA.__objc_const: 0xaf80
+  __DATA.__objc_selrefs: 0x3b78
+  __DATA.__objc_ivar: 0x7fc
+  __DATA.__objc_data: 0x14a0
+  __DATA.__data: 0x738
+  __DATA.__bss: 0x459
   __DATA.__common: 0x30
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/CoreGraphics

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  Functions: 3270
-  Symbols:   518
-  CStrings:  6393
+  Functions: 3296
+  Symbols:   520
+  CStrings:  6442
 
Symbols:
+ _CFDictionaryCreateMutable
+ _CFDictionaryGetValue
+ _CFDictionarySetValue
- _os_eligibility_get_domain_answer
CStrings:
+ "%@|"
+ "%s: could not create the health store for %{public}@"
+ "@\"PlatformEligibilityManager\""
+ "Authorization is set by a configuration profile and cannot be modified"
+ "DB error (%d) checking locked PPPC grant for %{public}@:%@; treating as locked"
+ "Ignoring AllowStandardUserToSetSystemService for %{public}@ (unsupported): identifier=%@"
+ "Override: skipping %{public}@ for %@ as its Authorization is unsupported for the service"
+ "PlatformEligibilityManager"
+ "Q32@0:8Q16@24"
+ "TB,N,V_macos_enrolledInLiveActivityNotification"
+ "TB,N,V_mdm_pppcGrantIsNonModifiable"
+ "TB,N,V_notifyLiveActivity"
+ "TB,V_targetAppAllowedByDefault"
+ "TCCD_MSG_MESSAGE_OPTION_NOTIFY_LIVE_ACTIVITY_KEY"
+ "UPDATE managed_overrides SET   admin_auth_value = ?,   auth_value = CASE WHEN ? = 1 AND auth_reason IN (?, ?) THEN auth_value ELSE ? END,   auth_reason = ?,   flags = ((flags | ?) & ~?),   last_modified = CAST(strftime('%s','now') AS INTEGER) WHERE service = ? AND client = ? AND client_type = ?"
+ "UPDATE managed_overrides SET auth_value = CASE WHEN admin_auth_value >= ? THEN ? ELSE ? END, auth_reason = ?, flags = 0, last_modified = CAST(strftime('%s','now') AS INTEGER) WHERE NOT ((flags & ?) AND NOT (flags & ?) AND instr(?, '|' || service || '|') > 0)"
+ "Update Access Record: rejecting update of %{public}@ for %@:%{public}d: authorization is set by a configuration profile and cannot be modified"
+ "^{?=Q*AiAIAIAQ}24@0:8Q16"
+ "^{__CFDictionary=}"
+ "_eligibilityManager"
+ "_entriesByDomain"
+ "_entryForDomain:"
+ "_macos_enrolledInLiveActivityNotification"
+ "_mdm_pppcGrantIsNonModifiable"
+ "_notifyLiveActivity"
+ "_powerIntensiveCalls:bundleID:"
+ "_registerForChangeNotificationOfEntry:"
+ "_targetAppAllowedByDefault"
+ "com.apple.developer.backup-utility"
+ "com.apple.os-eligibility-domain.change.calosoma"
+ "com.apple.os-eligibility-domain.change.cicindela"
+ "com.apple.os-eligibility-domain.change.harpalus"
+ "com.apple.os-eligibility-domain.change.scaphinotus"
+ "com.apple.tccd.eligibility-change.%llu"
+ "eligibilityAnswerForDomain:bundleID:"
+ "eligibilityOSGetDomainAnswerOptimized:"
+ "eligibilityOSGetDomainAnswerOptimized:bundleID:"
+ "failed to register change notification %s (status %u) for os eligibility domain type: %llu; its answer will not be cached, registration will be retried."
+ "i48@0:8@16@24@32^{?=BBBqiqi}40"
+ "initWithDomain:error:"
+ "macos_enrolledInLiveActivityNotification"
+ "mdm_pppcGrantIsNonModifiable"
+ "notifyLiveActivity"
+ "notifyLiveActivityOfAccessBy:forService:indirectObject:mdmConfigured:"
+ "readManagedOverrideNamed:forService:subject:record:"
+ "setMacos_enrolledInLiveActivityNotification:"
+ "setMdm_pppcGrantIsNonModifiable:"
+ "setNotifyLiveActivity:"
+ "setTargetAppAllowedByDefault:"
+ "targetAppAllowedByDefault"
+ "v24@0:8^{?=Q*AiAIAIAQ}16"
+ "v44@0:8@16@24@32B40"
+ "|"
- "FDA_WARNING"
- "UPDATE managed_overrides SET   admin_auth_value = ?,   auth_value = CASE WHEN auth_reason IN (?, ?) THEN auth_value ELSE ? END,   auth_reason = ?,   flags = ((flags | ?) & ~?),   last_modified = CAST(strftime('%s','now') AS INTEGER) WHERE service = ? AND client = ? AND client_type = ?"
- "UPDATE managed_overrides SET auth_value = CASE WHEN admin_auth_value >= ? THEN ? ELSE ? END, auth_reason = ?, flags = 0, last_modified = CAST(strftime('%s','now') AS INTEGER)"
- "com.apple.developer.full-disk-access"
```
