## GSS

> `/System/Library/Frameworks/GSS.framework/GSS`

```diff

-725.60.2.0.0
-  __TEXT.__text: 0x27fe0
+725.80.8.0.0
+  __TEXT.__text: 0x282cc
   __TEXT.__const: 0x44a
   __TEXT.__cstring: 0x3b55
   __TEXT.__oslogstring: 0xb

   __AUTH_CONST.__const: 0x2b8
   __AUTH_CONST.__cfstring: 0x8a0
   __AUTH_CONST.__auth_got: 0xf78
+  __AUTH.__thread_vars: 0x18
+  __AUTH.__thread_bss: 0x4
   __DATA.__data: 0x168
   __DATA.__bss: 0x28c
   __DATA.__common: 0x94

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libheimdal-asn1.dylib
   - /usr/lib/libresolv.9.dylib
-  Functions: 673
-  Symbols:   1523
+  Functions: 674
+  Symbols:   1527
   CStrings:  592
 
Symbols:
+ __tlv_bootstrap
+ _spnego_accept_depth
+ _spnego_accept_depth$tlv$init
+ _verify_mech_token
```
