## libimage4.dylib

> `/usr/lib/libimage4.dylib`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

 374.0.0.0.0
-  __TEXT.__text: 0x2bc38
+  __TEXT.__text: 0x2bc44
   __TEXT.__const: 0x1f4e0
   __TEXT.__cstring: 0x697e
   __TEXT.__oslogstring: 0x7e
Functions:
~ _CTImg4VerifyChain : 572 -> 580
~ _CTEvaluateCertsForPolicy : 732 -> 788
~ _CTEvaluateSatori : 68 -> 76
~ _CTEvaluateAcrt : 72 -> 80
~ _CTEvaluateUcrt : 72 -> 80
~ _CTEvaluateUcrtTestRoot : 64 -> 72
~ _CTEvaluateAppleSSLWithOptionalTemporalCheck : 380 -> 304
~ _CTEvaluateKeyTransparency : 472 -> 420
~ _CTEvaluateSEK : 208 -> 224
~ _CTEvaluateICDPFederation : 236 -> 244
~ _CTEvaluateVLTileSigning : 68 -> 76
~ _X509ChainCheckPathWithOptions : 1584 -> 1596
CStrings:
+ "@(#)VERSION:Darwin Image4 Library Version 7.0.0: Fri Dec 11 18:33:28 PST 2026; root:AppleImage4_libraries-374~11037/libimage4/RELEASE_ARM64E"
+ "Darwin Image4 Library Version 7.0.0: Fri Dec 11 18:33:28 PST 2026; root:AppleImage4_libraries-374~11037/libimage4/RELEASE_ARM64E"
- "@(#)VERSION:Darwin Image4 Library Version 7.0.0: Sat Nov 14 16:52:27 PST 2026; root:AppleImage4_libraries-374~10742/libimage4/RELEASE_ARM64E"
- "Darwin Image4 Library Version 7.0.0: Sat Nov 14 16:52:27 PST 2026; root:AppleImage4_libraries-374~10742/libimage4/RELEASE_ARM64E"
```
