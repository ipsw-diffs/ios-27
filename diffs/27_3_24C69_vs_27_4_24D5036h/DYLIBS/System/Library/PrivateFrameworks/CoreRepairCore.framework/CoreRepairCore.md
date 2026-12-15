## CoreRepairCore

> `/System/Library/PrivateFrameworks/CoreRepairCore.framework/CoreRepairCore`

```diff

-1307.60.23.0.0
-  __TEXT.__text: 0x9dd44
-  __TEXT.__objc_methlist: 0x512c
+1307.80.9.0.0
+  __TEXT.__text: 0x9fc04
+  __TEXT.__objc_methlist: 0x51b4
   __TEXT.__const: 0x888
-  __TEXT.__cstring: 0x8193
-  __TEXT.__oslogstring: 0xa99f
-  __TEXT.__gcc_except_tab: 0x1afc
-  __TEXT.__unwind_info: 0x1718
+  __TEXT.__cstring: 0x847f
+  __TEXT.__oslogstring: 0xab14
+  __TEXT.__gcc_except_tab: 0x1bac
+  __TEXT.__unwind_info: 0x1758
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0xf58
-  __DATA_CONST.__objc_classlist: 0x3e0
+  __DATA_CONST.__const: 0xfd8
+  __DATA_CONST.__objc_classlist: 0x3e8
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2998
+  __DATA_CONST.__objc_selrefs: 0x2a08
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x250
   __DATA_CONST.__objc_arraydata: 0xee8
-  __DATA_CONST.__got: 0x738
+  __DATA_CONST.__got: 0x750
   __AUTH_CONST.__const: 0x660
-  __AUTH_CONST.__cfstring: 0x98a0
-  __AUTH_CONST.__objc_const: 0x78f0
+  __AUTH_CONST.__cfstring: 0x9be0
+  __AUTH_CONST.__objc_const: 0x7980
   __AUTH_CONST.__objc_intobj: 0x408
   __AUTH_CONST.__objc_dictobj: 0x1e0
   __AUTH_CONST.__objc_arrayobj: 0xb58
-  __AUTH_CONST.__auth_got: 0xbf8
-  __AUTH.__objc_data: 0x1770
+  __AUTH_CONST.__auth_got: 0xc10
+  __AUTH.__objc_data: 0x17c0
   __DATA.__objc_ivar: 0x3b4
   __DATA.__data: 0x6b8
   __DATA.__bss: 0x238

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libamsupport.dylib
   - /usr/lib/libauthinstall.dylib
+  - /usr/lib/libcompression.dylib
   - /usr/lib/libimage4.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/updaters/libSavageRestoreInfo_iOS.dylib
   - /usr/lib/updaters/libSavageUpdater_iOS.dylib
-  Functions: 2851
-  Symbols:   714
-  CStrings:  2686
+  Functions: 2874
+  Symbols:   728
+  CStrings:  2724
 
Symbols:
+ _CRAST2AuthenticationErrorDomain
+ _OBJC_CLASS_$_CRAST2Authentication
+ _OBJC_METACLASS_$_CRAST2Authentication
+ _SecCertificateGetTypeID
+ _SecKeyCreateSignature
+ _compression_encode_buffer
+ _kCFBundleVersionKey
+ _kCRAST2HeaderCert
+ _kCRAST2HeaderSignature
+ _kCRAST2HeaderTime
+ _kCRAST2HeaderUserAgent
+ _kCRAST2HeaderVersion
+ _kMAOptionsBAAOIDProductType
+ _kSecKeyAlgorithmECDSASignatureMessageX962SHA256
CStrings:
+ "%02x"
+ "%@=%@"
+ "%lld"
+ "%s: DeviceIdentity failed: %@"
+ "%s: DeviceIdentity timed out after %llds"
+ "%s: Failed to encode certificate"
+ "%s: No certificates returned in certificates array"
+ "%s: Requesting BAA certificate from DeviceIdentity"
+ "%s: SecKeyCreateSignature failed: %@"
+ "%s: Successfully generated BAA authentication headers (time: %@)"
+ "+[CRAST2Authentication baaHeadersForBody:osVersion:error:]"
+ "+[CRAST2Authentication issueBAACredentials:certificates:error:]"
+ "-----END CERTIFICATE-----"
+ "."
+ "BuildVersion"
+ "CFBundleShortVersionString"
+ "Canonical string for digest: %@"
+ "DeviceClass"
+ "DeviceIdentity BAA issuance timed out after %llds"
+ "DeviceIdentity returned no private key"
+ "Failed to encode certificate for header"
+ "Failed to read defaults data: %@"
+ "No valid certificate returned by DeviceIdentity"
+ "No valid leaf certificate found in certificates"
+ "OS/%@; osVersion/%@ Device/%@; AST/1.7; BuildVersion/%@; %@/%@"
+ "OSVersion"
+ "ProductVersion"
+ "SecKeyCreateSignature failed"
+ "com.apple.corerepair.ast2auth"
+ "j9Th5smJpdztHwc+i39zIg"
+ "osVersion"
+ "unknown"
+ "v32@?0^{__SecKey=}8@\"NSArray\"16@\"NSError\"24"
+ "x-apple-baa-cert"
+ "x-apple-baa-sig"
+ "x-apple-baa-time"
+ "x-apple-baa-version"
+ "|"
```
