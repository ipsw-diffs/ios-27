## com.apple.driver.AppleAVE2

> `com.apple.driver.AppleAVE2`

```diff

-913.72.1.0.0
+913.75.1.0.0
   __TEXT.__const: 0x4b6c0
-  __TEXT.__cstring: 0x496b8
-  __TEXT.__os_log: 0x5e2d2
-  __TEXT_EXEC.__text: 0x1d46f8
+  __TEXT.__cstring: 0x49bd2
+  __TEXT.__os_log: 0x5e75b
+  __TEXT_EXEC.__text: 0x1d5d08
   __TEXT_EXEC.__auth_stubs: 0x7b0
   __DATA.__data: 0x2c8
   __DATA.__common: 0x130

   __DATA_CONST.__auth_got: 0x3d8
   __DATA_CONST.__got: 0xe8
   __DATA_CONST.__auth_ptr: 0x8
-  Functions: 2998
+  Functions: 3008
   Symbols:   0
-  CStrings:  9971
+  CStrings:  10002
 
CStrings:
+ "%lld %d AVE %s: %s:%d %s | failed to sanitize session %p %d %d"
+ "%lld %d AVE %s: %s:%d %s | failed to sanitize session %p %d %d\n"
+ "%lld %d AVE %s: %s:%d %s | invalid UCInfo min %p %lld %p %d %d"
+ "%lld %d AVE %s: %s:%d %s | invalid UCInfo min %p %lld %p %d %d\n"
+ "%lld %d AVE %s: %s:%d %s | invalid UCInfo min %p %lld %p %p %p %d"
+ "%lld %d AVE %s: %s:%d %s | invalid UCInfo min %p %lld %p %p %p %d\n"
+ "%lld %d AVE %s: %s:%d %s | invalid WP parameters %p ref %d"
+ "%lld %d AVE %s: %s:%d %s | invalid WP parameters %p ref %d\n"
+ "%lld %d AVE %s: %s:%d %s | invalid WP weight denominator %p %d %d %d"
+ "%lld %d AVE %s: %s:%d %s | invalid WP weight denominator %p %d %d %d\n"
+ "%lld %d AVE %s: %s:%d %s | wrong WP info %p %lld %p %u %d"
+ "%lld %d AVE %s: %s:%d %s | wrong WP info %p %lld %p %u %d\n"
+ "%lld %d AVE %s: %s:%d %s | wrong parameter %d %d %p %p"
+ "%lld %d AVE %s: %s:%d %s | wrong parameter %d %d %p %p\n"
+ "%lld %d AVE %s: %s:%d %s | wrong parameter %p %p %p %p"
+ "%lld %d AVE %s: %s:%d %s | wrong parameter %p %p %p %p\n"
+ "18:38:16"
+ "913.75.1"
+ "AVE_CheckWtPred"
+ "AVE_UCInfoMin_Check_Complete"
+ "AVE_UCInfoMin_Check_Flush"
+ "AVE_UCInfoMin_Check_Prepare"
+ "AVE_UCInfoMin_Check_Process"
+ "AVE_UCInfoMin_Check_Reset"
+ "AVE_UCInfoMin_Check_Start"
+ "AVE_UCInfoMin_Check_Stop"
+ "AVE_UCInfoMin_Sanitize_Session"
+ "AVE_WtPred_CheckRef(psWP, false, i) && AVE_WtPred_CheckRef(psWP, true, i)"
+ "AVE_WtPred_InRange(psWP->luma_log2_weight_denom, 0, iDenomMax) && AVE_WtPred_InRange(psWP->chroma_log2_weight_denom, 0, iDenomMax) && AVE_WtPred_InRange(psWP->delta_chroma_log2_weight_denom, -iDenomMax, iDenomMax) && AVE_WtPred_InRange(psWP->luma_log2_weight_denom + psWP->delta_chroma_log2_weight_denom, 0, iDenomMax)"
+ "Dec 11 2026"
+ "pIn != nullptr && pInitInfo != nullptr"
+ "pInitInfo != nullptr"
+ "pSessionCfg != nullptr && pPropCfg != nullptr && pVideoParams != nullptr && pVideoParamsDriver != nullptr"
+ "psWP != nullptr"
- "20:34:18"
- "913.72.1"
- "Nov 17 2026"
```
