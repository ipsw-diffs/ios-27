## PersonalizedSensingService

> `/System/Library/PrivateFrameworks/PersonalizedSensing.framework/XPCServices/PersonalizedSensingService.xpc/PersonalizedSensingService`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__auth_got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 504.0.8.0.0
-  __TEXT.__text: 0x146e08
+  __TEXT.__text: 0x147650
   __TEXT.__auth_stubs: 0x2570
-  __TEXT.__objc_stubs: 0xb440
+  __TEXT.__objc_stubs: 0xb480
   __TEXT.__objc_methlist: 0x6cf4
   __TEXT.__objc_classname: 0x15a5
   __TEXT.__objc_methtype: 0x100b
-  __TEXT.__cstring: 0xf1f0
-  __TEXT.__objc_methname: 0x13a0a
+  __TEXT.__cstring: 0xf5b0
+  __TEXT.__objc_methname: 0x13a2a
   __TEXT.__const: 0x567e
   __TEXT.__gcc_except_tab: 0xd58
   __TEXT.__oslogstring: 0xc635

   __TEXT.__swift_as_cont: 0x388
   __TEXT.__swift5_mpenum: 0x44
   __TEXT.__swift5_protos: 0x10
-  __TEXT.__unwind_info: 0x39f0
+  __TEXT.__unwind_info: 0x3a00
   __TEXT.__eh_frame: 0x452c
   __DATA_CONST.__const: 0xa229
-  __DATA_CONST.__cfstring: 0xeb60
+  __DATA_CONST.__cfstring: 0xed80
   __DATA_CONST.__objc_classlist: 0x488
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x70

   __DATA_CONST.__objc_floatobj: 0x1c0
   __DATA_CONST.__objc_doubleobj: 0x10
   __DATA_CONST.__auth_got: 0x12d0
-  __DATA_CONST.__got: 0xcf8
+  __DATA_CONST.__got: 0xd00
   __DATA_CONST.__auth_ptr: 0xa08
   __DATA.__objc_const: 0xec40
-  __DATA.__objc_selrefs: 0x3cc0
+  __DATA.__objc_selrefs: 0x3cd0
   __DATA.__objc_ivar: 0x910
   __DATA.__objc_data: 0x3a90
   __DATA.__data: 0x3480

   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 5978
-  Symbols:   15970
-  CStrings:  6170
+  Symbols:   15973
+  CStrings:  6168
 
Symbols:
+ -[MOEventBundleRankingInput pCountMaxNormalized]
+ -[MOEventBundleRankingInput pCountWeightedAverageNormalized]
+ -[MOEventBundleRankingInput pCountWeightedSumNormalized]
+ -[MOEventBundleRankingInput setPCountMaxNormalized:]
+ -[MOEventBundleRankingInput setPCountWeightedAverageNormalized:]
+ -[MOEventBundleRankingInput setPCountWeightedSumNormalized:]
+ _OBJC_CLASS_$_NSAssertionHandler
+ _OBJC_IVAR_$_MOEventBundleRankingInput._pCountMaxNormalized
+ _OBJC_IVAR_$_MOEventBundleRankingInput._pCountWeightedAverageNormalized
+ _OBJC_IVAR_$_MOEventBundleRankingInput._pCountWeightedSumNormalized
+ _objc_msgSend$currentHandler
+ _objc_msgSend$handleFailureInMethod:object:file:lineNumber:description:
+ _objc_msgSend$pCountMaxNormalized
+ _objc_msgSend$pCountWeightedAverageNormalized
+ _objc_msgSend$pCountWeightedSumNormalized
+ _objc_msgSend$setPCountMaxNormalized:
+ _objc_msgSend$setPCountWeightedAverageNormalized:
+ _objc_msgSend$setPCountWeightedSumNormalized:
- -[MOEventBundleRankingInput peopleCountMaxNormalized]
- -[MOEventBundleRankingInput peopleCountWeightedAverageNormalized]
- -[MOEventBundleRankingInput peopleCountWeightedSumNormalized]
- -[MOEventBundleRankingInput setPeopleCountMaxNormalized:]
- -[MOEventBundleRankingInput setPeopleCountWeightedAverageNormalized:]
- -[MOEventBundleRankingInput setPeopleCountWeightedSumNormalized:]
- _OBJC_IVAR_$_MOEventBundleRankingInput._peopleCountMaxNormalized
- _OBJC_IVAR_$_MOEventBundleRankingInput._peopleCountWeightedAverageNormalized
- _OBJC_IVAR_$_MOEventBundleRankingInput._peopleCountWeightedSumNormalized
- _objc_msgSend$peopleCountMaxNormalized
- _objc_msgSend$peopleCountWeightedAverageNormalized
- _objc_msgSend$peopleCountWeightedSumNormalized
- _objc_msgSend$setPeopleCountMaxNormalized:
- _objc_msgSend$setPeopleCountWeightedAverageNormalized:
- _objc_msgSend$setPeopleCountWeightedSumNormalized:
Functions:
~ -[MODefaultsManager objectForKey:] : 248 -> 332
~ -[MODefaultsManager objectForKeyWithoutLog:] : 164 -> 260
~ -[MODefaultsManager deleteObjectForKey:] : 236 -> 312
~ -[MODefaultsManager setObject:forKey:] : 264 -> 348
~ -[MODefaultsManager setObjectWithoutLog:forKey:] : 100 -> 216
~ -[MOEventBundleLabelFormat initWithFormat:capitalizationType:] : 200 -> 268
~ -[MOConfigurationManagerBase initWithDefaultsManager:enableTrialClient:eligibilityProvider:extendedRetentionBuildGateEnabledProvider:actionSuggestionsFeatureEnabledProvider:] : 468 -> 624
~ +[MODictionaryEncoder encodeDictionary:] : 320 -> 408
~ +[MODictionaryEncoder decodeToDictionary:] : 320 -> 408
~ -[MOResource initWithIdentifier:] : 172 -> 248
~ +[MOPlatformInfo isSeedBuild] : 112 -> 8
~ -[MOEventBundleLabelTemplate initWithConditionStrings:labels:context:] : 276 -> 336
~ -[MOEventBundleLabelTemplate initWithConditions:labels:context:] : 460 -> 520
~ -[MOEventBundleLabelTemplate initWithConditions:formats:context:] : 264 -> 324
~ +[MOEventBundleLabelLocalizer _Moments_LocalizedStringForKey:withTable:] : 604 -> 668
~ +[MOEventBundleLabelLocalizer _Moments_LocalizedStringWithFormat:arguments:] : 884 -> 952
~ -[MOTime initWithIdentifier:] : 204 -> 288
~ -[MOPlace initWithIdentifier:] : 192 -> 268
~ -[MOEventBundleRanking initWithUniverse:] : 164 -> 232
~ -[MOEventBundleRanking initWithConfigurationManager:] : 17080 -> 17140
~ -[MOEventBundleRanking _calculateRankingScore:withMinRecommendedBundleCountRequirement:] : 31272 -> 31368
~ -[MOEventBundleRanking _mergeScoresToBundles:usingScore:] : 1664 -> 1776
~ -[MOEventBundleRanking _submitEventBundleRankingAnalytics:withRankingInput:andSubmissionDate:] : 8852 -> 8980
~ -[MOEventBundleRanking updateTripMetaDataForRank:] : 1036 -> 1200
~ -[MOStringArrayTransformer transformedValue:] : 284 -> 380
~ -[MOStringArrayTransformer reverseTransformedValue:] : 256 -> 352
CStrings:
+ "Tf,N,V_pCountMaxNormalized"
+ "Tf,N,V_pCountWeightedAverageNormalized"
+ "Tf,N,V_pCountWeightedSumNormalized"
+ "_pCountMaxNormalized"
+ "_pCountWeightedAverageNormalized"
+ "_pCountWeightedSumNormalized"
+ "currentHandler"
+ "handleFailureInMethod:object:file:lineNumber:description:"
+ "setPCountMaxNormalized:"
+ "setPCountWeightedAverageNormalized:"
+ "setPCountWeightedSumNormalized:"
- "PlatformInfoOverrideIsSeedBuild"
- "Tf,N,V_peopleCountMaxNormalized"
- "Tf,N,V_peopleCountWeightedAverageNormalized"
- "Tf,N,V_peopleCountWeightedSumNormalized"
- "_peopleCountMaxNormalized"
- "_peopleCountWeightedAverageNormalized"
- "_peopleCountWeightedSumNormalized"
- "peopleCountMaxNormalized"
- "peopleCountWeightedAverageNormalized"
- "peopleCountWeightedSumNormalized"
- "setPeopleCountMaxNormalized:"
- "setPeopleCountWeightedAverageNormalized:"
- "setPeopleCountWeightedSumNormalized:"
```
