## demod

> `/usr/libexec/demod`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_capture`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_fieldmd`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_proto`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__data`

```diff

-1871.60.27.0.0
-  __TEXT.__text: 0x1093d8
-  __TEXT.__auth_stubs: 0x2670
-  __TEXT.__objc_stubs: 0x1c220
-  __TEXT.__objc_methlist: 0xdee4
+1871.80.12.0.0
+  __TEXT.__text: 0x10a638
+  __TEXT.__auth_stubs: 0x2790
+  __TEXT.__objc_stubs: 0x1c240
+  __TEXT.__objc_methlist: 0xdf6c
   __TEXT.__const: 0x6c0
-  __TEXT.__cstring: 0x11abc
-  __TEXT.__objc_classname: 0x191a
-  __TEXT.__objc_methtype: 0x4151
-  __TEXT.__gcc_except_tab: 0x4b54
-  __TEXT.__oslogstring: 0x1e20c
-  __TEXT.__objc_methname: 0x220a5
+  __TEXT.__cstring: 0x11cbc
+  __TEXT.__objc_classname: 0x192a
+  __TEXT.__objc_methtype: 0x4181
+  __TEXT.__gcc_except_tab: 0x4bd0
+  __TEXT.__oslogstring: 0x1e7bc
+  __TEXT.__objc_methname: 0x221a8
   __TEXT.__swift5_typeref: 0x278
   __TEXT.__swift5_capture: 0x19c
   __TEXT.__constg_swiftt: 0x80

   __TEXT.__swift5_assocty: 0x18
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_proto: 0x20
-  __TEXT.__unwind_info: 0x3e68
+  __TEXT.__unwind_info: 0x3ea0
   __TEXT.__eh_frame: 0x1020
-  __DATA_CONST.__const: 0x3540
-  __DATA_CONST.__cfstring: 0xf180
-  __DATA_CONST.__objc_classlist: 0x740
+  __DATA_CONST.__const: 0x3590
+  __DATA_CONST.__cfstring: 0xf240
+  __DATA_CONST.__objc_classlist: 0x748
   __DATA_CONST.__objc_catlist: 0x58
   __DATA_CONST.__objc_protolist: 0x170
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x60
-  __DATA_CONST.__objc_superrefs: 0x428
+  __DATA_CONST.__objc_superrefs: 0x430
   __DATA_CONST.__objc_intobj: 0x528
   __DATA_CONST.__objc_arraydata: 0x950
   __DATA_CONST.__objc_arrayobj: 0x480
   __DATA_CONST.__objc_doubleobj: 0x10
   __DATA_CONST.__objc_dictobj: 0x140
-  __DATA_CONST.__auth_got: 0x1348
-  __DATA_CONST.__got: 0x1258
+  __DATA_CONST.__auth_got: 0x13d8
+  __DATA_CONST.__got: 0x1278
   __DATA_CONST.__auth_ptr: 0x230
-  __DATA.__objc_const: 0x19cd8
-  __DATA.__objc_selrefs: 0x84f8
-  __DATA.__objc_ivar: 0xb68
-  __DATA.__objc_data: 0x4940
+  __DATA.__objc_const: 0x19dc8
+  __DATA.__objc_selrefs: 0x8518
+  __DATA.__objc_ivar: 0xb70
+  __DATA.__objc_data: 0x4990
   __DATA.__data: 0x2b08
   __DATA.__bss: 0x9c0
   - /System/Library/Frameworks/AVFoundation.framework/AVFoundation

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 6324
-  Symbols:   1251
-  CStrings:  11236
+  Functions: 6351
+  Symbols:   1273
+  CStrings:  11276
 
Symbols:
+ _kTCCHasPromptedForAllow
+ _kTCCInfoAllowStandardUserToSetSystemService
+ _kTCCInfoExpiredAt
+ _kTCCInfoLastModified
+ _tcc_authorization_record_create_with_subject
+ _tcc_authorization_record_get_allow_standard_user_to_set_system_service
+ _tcc_authorization_record_get_authorization_reason
+ _tcc_authorization_record_get_authorization_right
+ _tcc_authorization_record_get_authorization_value
+ _tcc_authorization_record_get_expired_at_date
+ _tcc_authorization_record_get_has_prompted_for_allow
+ _tcc_authorization_record_get_indirect_object_identity
+ _tcc_authorization_record_get_last_modified_date
+ _tcc_authorization_record_get_service
+ _tcc_authorization_record_get_subject_identity
+ _tcc_authorization_record_get_version
+ _tcc_authorization_set_authorization_with_authorization_record
+ _tcc_identity_copy_external_representation
+ _tcc_identity_create
+ _tcc_message_options_create
+ _tcc_message_options_set_reply_handler_policy
+ _tcc_server_create
+ _tcc_server_message_get_authorization_records_by_identity
+ _tcc_service_get_CF_name
- _TCCAccessCopyInformationForBundleId
- _TCCAccessSetForBundleId
CStrings:
+ "%s - Done getting tcc_authorization_record for bundle: %{public}@"
+ "%s - Failed to grant TCC resource:  %{public}@ to bundle:  %{public}@ permission:  %{public}@"
+ "%s - Found TCC record for service: %{public}@ with right: %llu"
+ "%s - Invalid right: %{public}@ for resource: %{public}@ - bundleID: %{public}@"
+ "%s - Set authorization timed out after %llu seconds - resource: %{public}@ - right: %llu - bundleID: %{public}@"
+ "%s - Skip unknown right for resource: %{public}@ - bundleID: %{public}@"
+ "%s - Skipping UNKNOWN record for TCC service:  %{public}@ - bundleID:  %{public}@"
+ "%s - TCC authorization records for bundle: %{public}@\n%{public}@"
+ "%s - TCCAccessResetForBundleId failed for resource: %{public}@ - bundleID: %{public}@"
+ "%s - _copyAllAuthorizationRecordsForBundleID failed - bundle ID: %{public}@"
+ "%s - permission must of either NSDictionary or NSNumber type - Type: %{public}@"
+ "%s - permission:  %{public}@ - resource:  %{public}@ - bundleID:  %{public}@"
+ "%s - resource: %{public}@ - bundleID: %{public}@"
+ "%s - resource: %{public}@ - bundleID: %{public}@ - right: %llu"
+ "%s - right must be of type NSNumber."
+ "%s - tcc_authorization_record_create_with_subject failed for resource: %{public}@ bundleID: %{public}@"
+ "%s - tcc_authorization_record_get_service failed for bundleID: %{public}@"
+ "%s - tcc_authorization_set_authorization_with_authorization_record failed for resource: %{public}@ - bundleID: %{public}@ - Error: %{public}@"
+ "%s - tcc_identity_create failed for bundle: %{public}@"
+ "%s - tcc_message_options_create failed for bundle: %{public}@"
+ "%s - tcc_server_create failed for bundle: %{public}@"
+ "%s - tcc_server_message_get_authorization_records_by_identity failed for bundleID: %{public}@ - Error: %{public}@"
+ "%s - tcc_service_get_CF_name returned nil for bundleID: %{public}@"
+ "-[MSDTCCPermissionHelper _copyAllAuthorizationRecordsForBundleID:]"
+ "-[MSDTCCPermissionHelper _copyAllAuthorizationRecordsForBundleID:]_block_invoke"
+ "-[MSDTCCPermissionHelper _setAuthorizationRight:forResource:bundleID:]"
+ "-[MSDTCCPermissionHelper _setAuthorizationRight:forResource:bundleID:]_block_invoke"
+ "-[MSDTCCPermissionHelper grantTCCPermission:forResource:toBundleID:]"
+ "-[MSDTCCPermissionHelper revokeTCCPermissionForResource:toBundleID:]"
+ "@\"MSDTCCPermissionHelper\""
+ "@40@0:8@16@24Q32"
+ "AuthorizationReason"
+ "AuthorizationValue"
+ "B40@0:8Q16@24@32"
+ "IndirectObjectIdentityDictionary"
+ "MSDTCCPermissionHelper"
+ "Right"
+ "SubjectIdentityDictionary"
+ "T@\"MSDTCCPermissionHelper\",&,V_tccPermissionHelper"
+ "T@\"NSSet\",&,N,V_tccResources"
+ "TB,?,N,VskipDataclassEnablement"
+ "_convertTCCAuthorizationRecord:toDictionaryForService:andRight:"
+ "_copyAllAuthorizationRecordsForBundleID:"
+ "_setAuthorizationRight:forResource:bundleID:"
+ "_tccPermissionHelper"
+ "_tccResources"
+ "kTCCServiceAccessibility"
+ "setTccPermissionHelper:"
+ "setTccResources:"
+ "tccPermissionHelper"
+ "tccResources"
+ "v16@?0^{__CFError=}8"
+ "v24@?0@\"NSObject<OS_tcc_authorization_record>\"8^{__CFError=}16"
- "%s - Failed to grant TCC resource:  %{public}@ to bundle:  %{public}@ isGranted:  %{bool}d"
- "%s - isGranted:  %{bool}d - resources:  %{public}@ - bundleID:  %{public}@"
- "%s - resource:  %{public}@ - isGranted:  %{bool}d"
- "-[MSDAppPrivacyPermissionsHelper getTCCPermissionsForBundleID:]"
- "-[MSDAppPrivacyPermissionsHelper grantTCCPermission:forResource:toBundleID:]"
- "B36@0:8B16@20@28"
- "Failed to grant permission for resource: %{public}@ to bundleID: %{public}@"
- "T@\"NSSet\",&,V_tccOwnedResources"
- "TCC info list: %{public}@"
- "_tccOwnedResources"
- "getTccOwnedResources"
- "setTccOwnedResources:"
- "tccOwnedResources"
```
