## FedStatsPlugin

> `/System/Library/PrivateFrameworks/FedStatsPlugin.framework/FedStatsPlugin`

```diff

-54.0.0.0.0
-  __TEXT.__text: 0x3300c
+56.0.0.0.0
+  __TEXT.__text: 0x385e0
   __TEXT.__objc_methlist: 0x20
-  __TEXT.__const: 0xf98
-  __TEXT.__constg_swiftt: 0x6a0
-  __TEXT.__swift5_typeref: 0x678
-  __TEXT.__swift5_fieldmd: 0x624
+  __TEXT.__const: 0x1028
+  __TEXT.__constg_swiftt: 0x710
+  __TEXT.__swift5_typeref: 0x782
+  __TEXT.__swift5_fieldmd: 0x62c
   __TEXT.__swift5_builtin: 0x28
-  __TEXT.__swift5_reflstr: 0x8c2
+  __TEXT.__swift5_reflstr: 0x7f2
   __TEXT.__swift5_assocty: 0x30
-  __TEXT.__swift5_proto: 0x48
-  __TEXT.__swift5_types: 0x58
-  __TEXT.__oslogstring: 0x198c
-  __TEXT.__cstring: 0xc23
+  __TEXT.__swift5_proto: 0x50
+  __TEXT.__swift5_types: 0x60
+  __TEXT.__oslogstring: 0x1b2c
+  __TEXT.__cstring: 0xc03
   __TEXT.__swift5_capture: 0xb4
   __TEXT.__swift5_protos: 0xc
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift_as_entry: 0x30
   __TEXT.__swift_as_ret: 0x28
   __TEXT.__swift_as_cont: 0x2c
-  __TEXT.__unwind_info: 0x7e0
-  __TEXT.__eh_frame: 0x1378
+  __TEXT.__unwind_info: 0x7f8
+  __TEXT.__eh_frame: 0x13a8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_classlist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x140
-  __DATA_CONST.__got: 0x348
-  __AUTH_CONST.__const: 0xbd8
-  __AUTH_CONST.__objc_const: 0xd80
-  __AUTH_CONST.__auth_got: 0xb88
+  __DATA_CONST.__got: 0x350
+  __AUTH_CONST.__const: 0xd08
+  __AUTH_CONST.__objc_const: 0xd40
+  __AUTH_CONST.__auth_got: 0xb98
   __AUTH.__objc_data: 0xf0
-  __AUTH.__data: 0xb90
-  __DATA.__data: 0x5a0
+  __AUTH.__data: 0xbb8
+  __DATA.__data: 0x5f8
   __DATA.__bss: 0x700
   __DATA.__common: 0xe0
   __DATA_DIRTY.__data: 0x208

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 541
-  Symbols:   455
-  CStrings:  203
+  Functions: 574
+  Symbols:   475
+  CStrings:  208
 
Symbols:
+ __DATA__TtC14FedStatsPlugin23DummyDonationParameters
+ __IVARS__TtC14FedStatsPlugin23DummyDonationParameters
+ __METACLASS_DATA__TtC14FedStatsPlugin23DummyDonationParameters
+ ___swift_memcpy25_8
+ ___swift_memcpy41_8
+ _log1p
+ _swift_release_x12
+ _swift_release_x9
+ _symbolic SDy_____SiG 15PriMLFoundation12CollectionIdV
+ _symbolic SaySDyS2SGG
+ _symbolic Say_____12collectionId_SDyS2SG12cohortValuestG 15PriMLFoundation12CollectionIdV
+ _symbolic SdSg
+ _symbolic _____ 14FedStatsPlugin17GammaDistributionV
+ _symbolic _____ 14FedStatsPlugin23DummyDonationParametersC
+ _symbolic _____ 14FedStatsPlugin28NegativeBinomialDistributionV
+ _symbolic _____12collectionId_SDyS2SG12cohortValuest 15PriMLFoundation12CollectionIdV
+ _symbolic _____Sg 14FedStatsPlugin23DummyDonationParametersC
+ _symbolic ______Sit 15PriMLFoundation12CollectionIdV
+ _symbolic _____ySDyS2SGG s11_SetStorageC
+ _symbolic _____ySDyS2SGG s23_ContiguousArrayStorageC
+ _symbolic _____y_____12collectionId_SDyS2SG12cohortValuestG s23_ContiguousArrayStorageC 15PriMLFoundation12CollectionIdV
+ _symbolic _____y_____G s11_SetStorageC 15PriMLFoundation12CollectionIdV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 15PriMLFoundation12CollectionIdV
+ _symbolic _____y_____SiG s18_DictionaryStorageC 15PriMLFoundation12CollectionIdV
+ _symbolic _____yypG s23_ContiguousArrayStorageC
+ _type_layout_string 14FedStatsPlugin17GammaDistributionV
+ _type_layout_string 14FedStatsPlugin28NegativeBinomialDistributionV
- __DATA__TtC14FedStatsPlugin25DefaultDonationParameters
- __IVARS__TtC14FedStatsPlugin25DefaultDonationParameters
- __METACLASS_DATA__TtC14FedStatsPlugin25DefaultDonationParameters
- _swift_release_x10
- _symbolic _____ 14FedStatsPlugin25DefaultDonationParametersC
- _symbolic _____Sg 14FedStatsPlugin25DefaultDonationParametersC
- _symbolic _____ySS_SStG s23_ContiguousArrayStorageC
CStrings:
+ "[%s] '%s' and '%s' must both be set, with r > 0 and 0 < q < 1"
+ "[%s] '%s' has repeated cohort %s"
+ "[%s] '%s' must be a non-empty array of dictionaries"
+ "[%s] Adding %ld dummy donation(s) to %s"
+ "[%s] Default data point not encodable, skipping donation for %s"
+ "[%s] Donating to %ld collection(s)"
+ "[%s] Dropping %ld data points in unlisted cohort %s"
+ "[%s] Dummy donation parameters aren't supported with a Morpheus encoder"
+ "[%s] Dummy donation parameters configured"
+ "[%s] Encoding %ld data points and %ld donation(s) for collection %s"
+ "[%s] Invalid distribution for r=%f, q=%f, P=%ld"
+ "[%s] Invalid expectedPopulationSize value %ld"
+ "[%s] No dummy donation parameters are set, continuing without dummy donations"
+ "[%s] cohortParameters row keys %s don't match the recipe's cohorts %s"
+ "[%s] r=%f, q=%f achieve delta=%f, above the stated delta=%f at epsilon=%f"
+ "[%s] r=%f, q=%f are too large to verify on device"
+ "[%s] r=%f, q=%f expect %f dummies per cohort, above %f"
+ "cohortParameters"
+ "dummyDonationParameters"
+ "expectedPopulationSize"
- "Invalid row count for row %s, with first row count %s"
- "No expected cohort size for cohorts %s"
- "No expected cohort size value for cohorts %s"
- "Privacy parameter `expectedCohortSizes` has repeated values for %s"
- "[%s] Adding %ld default values = %s"
- "[%s] Default donation parameters configured"
- "[%s] Encoding %ld data points for collection %s"
- "[%s] Invalid defaultExpectedCohortSize value %ld"
- "[%s] Missing expectedCohortSize for %s"
- "[%s] No default donation parameters are set, continuing without injecting default values"
- "[%s] This should never happen, no field values for %s"
- "defaultDonationParameters"
- "defaultExpectedCohortSize"
- "expectedCohortSize"
- "expectedCohortSizes"
```
