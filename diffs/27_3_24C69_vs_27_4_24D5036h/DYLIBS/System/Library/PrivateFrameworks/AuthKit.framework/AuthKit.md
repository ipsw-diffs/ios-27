## AuthKit

> `/System/Library/PrivateFrameworks/AuthKit.framework/AuthKit`

```diff

-560.250.6.2.0
-  __TEXT.__text: 0x1ae1dc
-  __TEXT.__objc_methlist: 0x10ccc
+560.375.1.1.0
+  __TEXT.__text: 0x1af078
+  __TEXT.__objc_methlist: 0x10db4
   __TEXT.__const: 0xd40
-  __TEXT.__cstring: 0x137b7
+  __TEXT.__cstring: 0x13853
   __TEXT.__oslogstring: 0x167ee
   __TEXT.__gcc_except_tab: 0x67c4
   __TEXT.__dlopen_cstrs: 0x267
   __TEXT.__ustring: 0x3be
-  __TEXT.__unwind_info: 0x4a10
+  __TEXT.__unwind_info: 0x4a30
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x7b88
-  __DATA_CONST.__objc_classlist: 0x810
+  __DATA_CONST.__const: 0x7b98
+  __DATA_CONST.__objc_classlist: 0x818
   __DATA_CONST.__objc_catlist: 0x88
   __DATA_CONST.__objc_protolist: 0x268
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x84d0
+  __DATA_CONST.__objc_selrefs: 0x8518
   __DATA_CONST.__objc_protorefs: 0xf8
-  __DATA_CONST.__objc_superrefs: 0x508
+  __DATA_CONST.__objc_superrefs: 0x510
   __DATA_CONST.__objc_arraydata: 0x358
-  __DATA_CONST.__got: 0xbe0
+  __DATA_CONST.__got: 0xbe8
   __AUTH_CONST.__const: 0x1460
-  __AUTH_CONST.__cfstring: 0x14920
-  __AUTH_CONST.__objc_const: 0x30240
+  __AUTH_CONST.__cfstring: 0x14a00
+  __AUTH_CONST.__objc_const: 0x30908
   __AUTH_CONST.__objc_intobj: 0x300
   __AUTH_CONST.__objc_dictobj: 0x410
   __AUTH_CONST.__objc_arrayobj: 0x90
   __AUTH_CONST.__auth_got: 0x528
-  __AUTH.__objc_data: 0x3750
-  __DATA.__objc_ivar: 0x12c4
+  __AUTH.__objc_data: 0x37a0
+  __DATA.__objc_ivar: 0x12ec
   __DATA.__data: 0x1dd0
   __DATA.__bss: 0x708
   __DATA_DIRTY.__objc_data: 0x1950

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 6260
-  Symbols:   12643
-  CStrings:  4768
+  Functions: 6278
+  Symbols:   12682
+  CStrings:  4775
 
Symbols:
+ +[AKPasskeyAuthorizationCredential supportsSecureCoding]
+ -[AKAppleIDAuthenticationContext(Accounts) shouldMatchAccountByUsername]
+ -[AKPasskeyAuthorizationCredential .cxx_destruct]
+ -[AKPasskeyAuthorizationCredential authenticatorData]
+ -[AKPasskeyAuthorizationCredential clientDataJSON]
+ -[AKPasskeyAuthorizationCredential credentialID]
+ -[AKPasskeyAuthorizationCredential description]
+ -[AKPasskeyAuthorizationCredential encodeWithCoder:]
+ -[AKPasskeyAuthorizationCredential extensionData]
+ -[AKPasskeyAuthorizationCredential initWithCoder:]
+ -[AKPasskeyAuthorizationCredential initWithUserIdentifier:requestID:credentialID:authenticatorData:clientDataJSON:signature:userHandle:prfOutput:extensionData:]
+ -[AKPasskeyAuthorizationCredential prfOutput]
+ -[AKPasskeyAuthorizationCredential requestID]
+ -[AKPasskeyAuthorizationCredential signature]
+ -[AKPasskeyAuthorizationCredential userHandle]
+ -[AKPasskeyAuthorizationCredential userIdentifier]
+ -[AKUserInformation passkeyDBRCredentialIDsWithRecord]
+ -[AKUserInformation setPasskeyDBRCredentialIDsWithRecord:]
+ _AKURLBagKeyStartPasskeyAuthentication
+ _OBJC_CLASS_$_AKPasskeyAuthorizationCredential
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._authenticatorData
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._clientDataJSON
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._credentialID
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._extensionData
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._prfOutput
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._requestID
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._signature
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._userHandle
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._userIdentifier
+ _OBJC_IVAR_$_AKUserInformation._passkeyDBRCredentialIDsWithRecord
+ _OBJC_METACLASS_$_AKPasskeyAuthorizationCredential
+ __OBJC_$_CLASS_METHODS_AKPasskeyAuthorizationCredential
+ __OBJC_$_CLASS_PROP_LIST_AKPasskeyAuthorizationCredential
+ __OBJC_$_INSTANCE_METHODS_AKPasskeyAuthorizationCredential
+ __OBJC_$_INSTANCE_VARIABLES_AKPasskeyAuthorizationCredential
+ __OBJC_$_PROP_LIST_AKPasskeyAuthorizationCredential
+ __OBJC_CLASS_PROTOCOLS_$_AKPasskeyAuthorizationCredential
+ __OBJC_CLASS_RO_$_AKPasskeyAuthorizationCredential
+ __OBJC_METACLASS_RO_$_AKPasskeyAuthorizationCredential
CStrings:
+ "EphemeralAuthSkipMatchAccountByUsername"
+ "_clientDataJSON"
+ "_extensionData"
+ "_passkeyDBRCredentialIDsWithRecord"
+ "_requestID"
+ "_userHandle"
+ "startPasskeyAuthentication"
```
