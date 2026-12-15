## AssistantServices

> `/System/Library/PrivateFrameworks/AssistantServices.framework/AssistantServices`

```diff

-3610.19.4.11.1
-  __TEXT.__text: 0x1a9808
-  __TEXT.__objc_methlist: 0x1f79c
+3615.1.3.0.0
+  __TEXT.__text: 0x1aa0c0
+  __TEXT.__objc_methlist: 0x1f804
   __TEXT.__const: 0x3e0
   __TEXT.__dlopen_cstrs: 0x538
   __TEXT.__gcc_except_tab: 0x2334
-  __TEXT.__cstring: 0x3e891
-  __TEXT.__oslogstring: 0x10709
+  __TEXT.__cstring: 0x3e95c
+  __TEXT.__oslogstring: 0x10770
   __TEXT.__ustring: 0x2ac
-  __TEXT.__unwind_info: 0x8418
+  __TEXT.__unwind_info: 0x8440
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x2a8
   __DATA_CONST.__objc_protolist: 0x608
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xc4b0
+  __DATA_CONST.__objc_selrefs: 0xc4f8
   __DATA_CONST.__objc_protorefs: 0x178
   __DATA_CONST.__objc_superrefs: 0xf18
   __DATA_CONST.__objc_arraydata: 0x2308
   __DATA_CONST.__got: 0x1838
   __AUTH_CONST.__const: 0x3ee0
-  __AUTH_CONST.__cfstring: 0x28d60
-  __AUTH_CONST.__objc_const: 0x36b48
+  __AUTH_CONST.__cfstring: 0x28dc0
+  __AUTH_CONST.__objc_const: 0x36ba8
   __AUTH_CONST.__objc_intobj: 0x2730
   __AUTH_CONST.__objc_dictobj: 0xd20
   __AUTH_CONST.__objc_arrayobj: 0x5b8

   __AUTH.__data: 0x280
   __AUTH.__thread_vars: 0x30
   __AUTH.__thread_bss: 0x10
-  __DATA.__objc_ivar: 0x2604
+  __DATA.__objc_ivar: 0x2610
   __DATA.__data: 0x4988
-  __DATA.__bss: 0x14f0
+  __DATA.__bss: 0x14f8
   __DATA.__common: 0x18
   __DATA_DIRTY.__objc_data: 0x1108
   __DATA_DIRTY.__data: 0x18

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 12375
-  Symbols:   22664
-  CStrings:  8813
+  Functions: 12388
+  Symbols:   22681
+  CStrings:  8818
 
Symbols:
+ +[AFLocalization _featureGateAppliesToThisDevice]
+ +[AFLocalization _setFeatureGateAppliesOverrideForTesting:]
+ +[AFVoiceInfo(AFLocalizationAdditions) _allVoicesForSiriSessionLanguage:includeGatedVoices:]
+ -[AFLocalization _loadInfoForVoicesWithLanguageCode:includeGatedVoices:]
+ -[AFLocalization _voiceMapsIncludingGatedVoices:]
+ -[AFLocalization _voiceNamesForOutputLanguageCode:gender:includeGatedVoices:]
+ -[AFLocalization _voicesFromVoiceMapWithLanguage:includeGatedVoices:]
+ -[AFPreferences(Accessibility) removeAppleIntelligenceFallback]
+ GCC_except_table10045
+ GCC_except_table10050
+ GCC_except_table10180
+ GCC_except_table10390
+ GCC_except_table10430
+ GCC_except_table10461
+ GCC_except_table10466
+ GCC_except_table10467
+ GCC_except_table10471
+ GCC_except_table10660
+ GCC_except_table10831
+ GCC_except_table10860
+ GCC_except_table10957
+ GCC_except_table10961
+ GCC_except_table10965
+ GCC_except_table10994
+ GCC_except_table11348
+ GCC_except_table11350
+ GCC_except_table11353
+ GCC_except_table11365
+ GCC_except_table11436
+ GCC_except_table11457
+ GCC_except_table11482
+ GCC_except_table11488
+ GCC_except_table11647
+ GCC_except_table11651
+ GCC_except_table11656
+ GCC_except_table11662
+ GCC_except_table11666
+ GCC_except_table11672
+ GCC_except_table11879
+ GCC_except_table12203
+ GCC_except_table12337
+ GCC_except_table12340
+ GCC_except_table12342
+ GCC_except_table7035
+ GCC_except_table7183
+ GCC_except_table7328
+ GCC_except_table7566
+ GCC_except_table7575
+ GCC_except_table7593
+ GCC_except_table7968
+ GCC_except_table7972
+ GCC_except_table8017
+ GCC_except_table8023
+ GCC_except_table8048
+ GCC_except_table8054
+ GCC_except_table8280
+ GCC_except_table8389
+ GCC_except_table8400
+ GCC_except_table8433
+ GCC_except_table8436
+ GCC_except_table8514
+ GCC_except_table8521
+ GCC_except_table8533
+ GCC_except_table8544
+ GCC_except_table8559
+ GCC_except_table8645
+ GCC_except_table8647
+ GCC_except_table8671
+ GCC_except_table8794
+ GCC_except_table8857
+ GCC_except_table8860
+ GCC_except_table8864
+ GCC_except_table8881
+ GCC_except_table8895
+ GCC_except_table8972
+ GCC_except_table9030
+ GCC_except_table9056
+ GCC_except_table9083
+ GCC_except_table9347
+ GCC_except_table9493
+ GCC_except_table9507
+ GCC_except_table9552
+ GCC_except_table9652
+ GCC_except_table9756
+ GCC_except_table9856
+ _AFCleanup2026IncidentMetadata
+ _AFIsAffectedBy2026Incident
+ _AFIsMitigated2026IncidentByThisBuildUpdate
+ _OBJC_IVAR_$_AFLocalization._cachedUngatedVoiceMaps
+ _OBJC_IVAR_$_AFLocalization._cachedUngatedVoiceMapsSource
+ _OBJC_IVAR_$_AFLocalization._cachedVoiceMapsSignature
+ _OBJC_IVAR_$_AFLocalization._cachedVoiceMapsUnfilteredSource
+ ___copy_constructor_8_8_s0_s8_s16_s24
+ ___move_assignment_8_8_s0_s8_s16_s24
+ _sFeatureGateOverrideForTesting
- GCC_except_table10032
- GCC_except_table10037
- GCC_except_table10167
- GCC_except_table10377
- GCC_except_table10417
- GCC_except_table10448
- GCC_except_table10453
- GCC_except_table10454
- GCC_except_table10458
- GCC_except_table10647
- GCC_except_table10818
- GCC_except_table10847
- GCC_except_table10944
- GCC_except_table10948
- GCC_except_table10952
- GCC_except_table10981
- GCC_except_table11335
- GCC_except_table11337
- GCC_except_table11340
- GCC_except_table11352
- GCC_except_table11423
- GCC_except_table11444
- GCC_except_table11469
- GCC_except_table11475
- GCC_except_table11634
- GCC_except_table11638
- GCC_except_table11640
- GCC_except_table11643
- GCC_except_table11649
- GCC_except_table11659
- GCC_except_table11866
- GCC_except_table12190
- GCC_except_table12324
- GCC_except_table12327
- GCC_except_table12329
- GCC_except_table7034
- GCC_except_table7182
- GCC_except_table7327
- GCC_except_table7565
- GCC_except_table7574
- GCC_except_table7592
- GCC_except_table7967
- GCC_except_table7971
- GCC_except_table8016
- GCC_except_table8022
- GCC_except_table8047
- GCC_except_table8053
- GCC_except_table8279
- GCC_except_table8388
- GCC_except_table8399
- GCC_except_table8432
- GCC_except_table8435
- GCC_except_table8512
- GCC_except_table8516
- GCC_except_table8526
- GCC_except_table8537
- GCC_except_table8550
- GCC_except_table8635
- GCC_except_table8637
- GCC_except_table8661
- GCC_except_table8784
- GCC_except_table8847
- GCC_except_table8850
- GCC_except_table8854
- GCC_except_table8871
- GCC_except_table8885
- GCC_except_table8962
- GCC_except_table9020
- GCC_except_table9046
- GCC_except_table9073
- GCC_except_table9337
- GCC_except_table9483
- GCC_except_table9497
- GCC_except_table9542
- GCC_except_table9639
- GCC_except_table9743
- GCC_except_table9843
- _OBJC_IVAR_$_AFLocalization._cachedVoiceMapsSource
CStrings:
+ "%s siriAIEnabled=%{BOOL}d siriAIEverAvailable=%{BOOL}d optInStatusVersionMissing=%{BOOL}d → %{BOOL}d"
+ "+[AFVoiceInfo(AFLocalizationAdditions) _allVoicesForSiriSessionLanguage:includeGatedVoices:]"
+ "-[AFLocalization _loadInfoForVoicesWithLanguageCode:includeGatedVoices:]"
+ "-[AFLocalization _voicesFromVoiceMapWithLanguage:includeGatedVoices:]"
+ "AFIsAffectedBy2026Incident"
+ "SiriAIDowngradeWithoutDataSharingV3Completed"
+ "com.apple.gms.availability"
+ "com.apple.gms.enhancedSiri.wasEverAvailable"
- "+[AFVoiceInfo(AFLocalizationAdditions) allVoicesForSiriSessionLanguage:]"
- "-[AFLocalization _voicesFromVoiceMapWithLanguage:]"
- "-[AFLocalization loadInfoForVoicesWithLanguageCode:]"
```
