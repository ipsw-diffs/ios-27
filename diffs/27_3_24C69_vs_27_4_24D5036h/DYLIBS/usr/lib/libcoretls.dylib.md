## libcoretls.dylib

> `/usr/lib/libcoretls.dylib`

```diff

-189.40.2.0.0
-  __TEXT.__text: 0x12168
+189.80.7.0.0
+  __TEXT.__text: 0x121ec
   __TEXT.__const: 0x300
-  __TEXT.__cstring: 0x3cfa
+  __TEXT.__cstring: 0x3d54
   __TEXT.__dlopen_cstrs: 0x58
   __TEXT.__unwind_info: 0x408
   __TEXT.__auth_stubs: 0x0

   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation
   - /System/Library/PrivateFrameworks/SoftLinking.framework/SoftLinking
   - /usr/lib/libSystem.B.dylib
-  Functions: 370
-  Symbols:   535
-  CStrings:  509
+  Functions: 371
+  Symbols:   536
+  CStrings:  511
 
Symbols:
+ _SSLSessionDataCheck
Functions:
~ _SSLProcessKeyExchange : 1232 -> 1228
~ _tls_handshake_set_ciphersuites_internal : 276 -> 280
~ _SSLProcessClientHello : 1164 -> 1212
~ _tls_handshake_set_sigalgs : 216 -> 220
~ _tls_handshake_set_curves : 196 -> 200
~ _tls_handshake_set_ocsp_responder_id_list : 68 -> 72
~ _tls_handshake_set_sct_list : 68 -> 72
+ _SSLSessionDataCheck
~ _SSLClientValidateSessionDataBefore : 144 -> 124
~ _SSLInstallSessionFromData : 292 -> 248
~ _SSLDecodeDHKeyParams : 320 -> 336
~ _SSLProcessServerHello : 576 -> 624
~ _SSLProcessServerHelloExtensions : 996 -> 1000
~ _SSLServerValidateSessionData : 256 -> 212
~ _SSLEncodeKeyExchange.cold.1 : 276 -> 280
CStrings:
+ "SSLProcessClientHello: sessionIDLen too big\n"
+ "SSLProcessServerHello: sessionIDLen too big\n"
```
