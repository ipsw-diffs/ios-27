## CoreCDP

> `/System/Library/PrivateFrameworks/CoreCDP.framework/CoreCDP`

```diff

-448.250.5.0.0
-  __TEXT.__text: 0x4fbf0
-  __TEXT.__objc_methlist: 0x3adc
-  __TEXT.__const: 0x14e4
-  __TEXT.__gcc_except_tab: 0x1114
-  __TEXT.__oslogstring: 0x91ef
-  __TEXT.__cstring: 0x6856
+448.375.1.0.0
+  __TEXT.__text: 0x50e1c
+  __TEXT.__objc_methlist: 0x3bb4
+  __TEXT.__const: 0x14ec
+  __TEXT.__gcc_except_tab: 0x117c
+  __TEXT.__oslogstring: 0x94c6
+  __TEXT.__cstring: 0x6954
   __TEXT.__dlopen_cstrs: 0xca
   __TEXT.__ustring: 0x28
-  __TEXT.__unwind_info: 0x1678
+  __TEXT.__unwind_info: 0x16d8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x3028
-  __DATA_CONST.__objc_classlist: 0x1a8
+  __DATA_CONST.__const: 0x3060
+  __DATA_CONST.__objc_classlist: 0x1b0
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0xa8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2210
+  __DATA_CONST.__objc_selrefs: 0x2248
   __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__objc_superrefs: 0xe8
+  __DATA_CONST.__objc_superrefs: 0xf0
   __DATA_CONST.__objc_arraydata: 0xf8
-  __DATA_CONST.__got: 0x4f8
+  __DATA_CONST.__got: 0x500
   __AUTH_CONST.__const: 0x650
-  __AUTH_CONST.__cfstring: 0x4100
-  __AUTH_CONST.__objc_const: 0x8878
+  __AUTH_CONST.__cfstring: 0x41c0
+  __AUTH_CONST.__objc_const: 0x8ac8
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__auth_got: 0x878
-  __DATA.__objc_ivar: 0x300
+  __AUTH.__objc_data: 0x50
+  __DATA.__objc_ivar: 0x30c
   __DATA.__data: 0x11a8
-  __DATA.__bss: 0x151
+  __DATA.__bss: 0x159
   __DATA.__common: 0x20
   __DATA_DIRTY.__objc_data: 0x1090
   __DATA_DIRTY.__data: 0x8

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 2411
-  Symbols:   3923
-  CStrings:  1662
+  Functions: 2434
+  Symbols:   3960
+  CStrings:  1681
 
Symbols:
+ +[CDPPasskeyRecordRequest supportsSecureCoding]
+ +[CDPUtilities isDBRServerRecreationTestSkipSetupEnabled]
+ -[CDPPasskeyRecordRequest .cxx_destruct]
+ -[CDPPasskeyRecordRequest copyWithZone:]
+ -[CDPPasskeyRecordRequest credentialID]
+ -[CDPPasskeyRecordRequest description]
+ -[CDPPasskeyRecordRequest encodeWithCoder:]
+ -[CDPPasskeyRecordRequest force]
+ -[CDPPasskeyRecordRequest initWithCoder:]
+ -[CDPPasskeyRecordRequest initWithCredentialID:prfOutput:force:]
+ -[CDPPasskeyRecordRequest prfOutput]
+ -[CDPProtectedCloudStorageProxyImpl pdpPCSRegisterPasskey:credentialID:prfOutput:force:completion:]
+ -[CDPStateController beginCreateDBRRecordForPasskeyWithCredentialID:prfOutput:force:completion:]
+ GCC_except_table100
+ GCC_except_table107
+ GCC_except_table114
+ GCC_except_table121
+ GCC_except_table134
+ GCC_except_table136
+ GCC_except_table139
+ GCC_except_table142
+ GCC_except_table145
+ GCC_except_table148
+ GCC_except_table151
+ GCC_except_table153
+ GCC_except_table156
+ GCC_except_table159
+ GCC_except_table34
+ GCC_except_table42
+ GCC_except_table43
+ GCC_except_table52
+ GCC_except_table65
+ GCC_except_table68
+ GCC_except_table71
+ GCC_except_table74
+ GCC_except_table97
+ _OBJC_CLASS_$_CDPPasskeyRecordRequest
+ _OBJC_IVAR_$_CDPPasskeyRecordRequest._credentialID
+ _OBJC_IVAR_$_CDPPasskeyRecordRequest._force
+ _OBJC_IVAR_$_CDPPasskeyRecordRequest._prfOutput
+ _OBJC_METACLASS_$_CDPPasskeyRecordRequest
+ _ProtectedCloudStorageLibraryCore
+ __OBJC_$_CLASS_METHODS_CDPPasskeyRecordRequest
+ __OBJC_$_CLASS_PROP_LIST_CDPPasskeyRecordRequest
+ __OBJC_$_INSTANCE_METHODS_CDPPasskeyRecordRequest
+ __OBJC_$_INSTANCE_VARIABLES_CDPPasskeyRecordRequest
+ __OBJC_$_PROP_LIST_CDPPasskeyRecordRequest
+ __OBJC_CLASS_PROTOCOLS_$_CDPPasskeyRecordRequest
+ __OBJC_CLASS_RO_$_CDPPasskeyRecordRequest
+ __OBJC_METACLASS_RO_$_CDPPasskeyRecordRequest
+ ___96-[CDPStateController beginCreateDBRRecordForPasskeyWithCredentialID:prfOutput:force:completion:]_block_invoke
+ ___99-[CDPProtectedCloudStorageProxyImpl pdpPCSRegisterPasskey:credentialID:prfOutput:force:completion:]_block_invoke
+ ___block_descriptor_64_e8_32bs40r_e28_v24?0"NSData"8"NSError"16lr40l8s32l8
+ ___getPCSDBRRegisterPasskeySymbolLoc_block_invoke
+ _getPCSDBRRegisterPasskeySymbolLoc
+ _getPCSDBRRegisterPasskeySymbolLoc.ptr
+ _kCDPAnalyticsPasskeyRecordCreationEvent
+ _kCDPAnalyticsPasskeyRecordCreationStartEvent
- GCC_except_table106
- GCC_except_table113
- GCC_except_table122
- GCC_except_table132
- GCC_except_table135
- GCC_except_table138
- GCC_except_table141
- GCC_except_table144
- GCC_except_table147
- GCC_except_table149
- GCC_except_table152
- GCC_except_table155
- GCC_except_table33
- GCC_except_table44
- GCC_except_table53
- GCC_except_table64
- GCC_except_table67
- GCC_except_table70
- GCC_except_table73
- GCC_except_table96
- GCC_except_table99
CStrings:
+ "<CDPPasskeyRecordRequest: credentialID is %@ missing, prfOutput is %@ missing, force=%d>"
+ "BEGIN [%lld]: CreatePasskeyDBRRecord  enableTelemetry=YES "
+ "BEGIN [%lld]: CreatePasskeyDBRRecordPCS  enableTelemetry=YES "
+ "CreatePasskeyDBRRecord"
+ "CreatePasskeyDBRRecordPCS"
+ "DBRServerRecreationTestSkipSetup"
+ "END [%lld] %fs: CreatePasskeyDBRRecord  Error=%{public,signpost.telemetry:number1,name=Error}d "
+ "END [%lld] %fs: CreatePasskeyDBRRecordPCS  Error=%{public,signpost.telemetry:number1,name=Error}d "
+ "PCS does not export PCSDBRRegisterPasskey, cannot create the passkey record"
+ "PCSDBRRegisterPasskey"
+ "Passkey recovery record creation completed with salt length=%lu error=%{public}@/%{public}ld"
+ "Requesting passkey recovery record creation, force=%{BOOL}d..."
+ "XPC Error while creating passkey recovery record: %@"
+ "_credentialID"
+ "_prfOutput"
+ "cdp/passkey-record-creation"
+ "com.apple.corecdp.passkeyRecordCreation"
+ "com.apple.corecdp.passkeyRecordCreationStart"
+ "pdpPCSRegisterPasskey called with parameters: %@"
```
