## iTunesCloud

> `/System/Library/PrivateFrameworks/iTunesCloud.framework/iTunesCloud`

```diff

-4026.300.16.0.0
-  __TEXT.__text: 0x3cc2a4
-  __TEXT.__objc_methlist: 0x189e4
+4026.400.9.0.0
+  __TEXT.__text: 0x3cd114
+  __TEXT.__objc_methlist: 0x18a4c
   __TEXT.__const: 0x225f8
   __TEXT.__dlopen_cstrs: 0x4cf
   __TEXT.__gcc_except_tab: 0x2b88
-  __TEXT.__cstring: 0x17c9a
-  __TEXT.__oslogstring: 0x222f0
+  __TEXT.__cstring: 0x17ce4
+  __TEXT.__oslogstring: 0x223d6
   __TEXT.__ustring: 0x8e
-  __TEXT.__unwind_info: 0x6b78
+  __TEXT.__unwind_info: 0x6ba8
   __TEXT.__eh_frame: 0x50
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x74f0
+  __DATA_CONST.__const: 0x75f0
   __DATA_CONST.__objc_classlist: 0xdd0
   __DATA_CONST.__objc_catlist: 0x78
   __DATA_CONST.__objc_protolist: 0x300
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xa688
+  __DATA_CONST.__objc_selrefs: 0xa6d8
   __DATA_CONST.__objc_protorefs: 0xc8
   __DATA_CONST.__objc_superrefs: 0xc00
   __DATA_CONST.__objc_arraydata: 0x498
-  __DATA_CONST.__got: 0x1090
-  __AUTH_CONST.__const: 0x185d8
-  __AUTH_CONST.__cfstring: 0x18bc0
-  __AUTH_CONST.__objc_const: 0x31b00
+  __DATA_CONST.__got: 0x10a8
+  __AUTH_CONST.__const: 0x185f8
+  __AUTH_CONST.__cfstring: 0x18b80
+  __AUTH_CONST.__objc_const: 0x31ab0
   __AUTH_CONST.__objc_intobj: 0x480
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__objc_dictobj: 0x258
   __AUTH_CONST.__auth_got: 0xa70
   __AUTH.__objc_data: 0x230
-  __DATA.__objc_ivar: 0x24f0
+  __DATA.__objc_ivar: 0x24e0
   __DATA.__data: 0x30c8
   __DATA.__bss: 0x540
   __DATA.__common: 0xb88

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  Functions: 10203
-  Symbols:   17913
-  CStrings:  5506
+  Functions: 10219
+  Symbols:   17934
+  CStrings:  5511
 
Symbols:
+ +[ICMusicSubscriptionStatusRequestOperation loadAgeCategoryForRequestContext:completion:]
+ -[ACAccount(ICAccountAdditions) ic_ageCategory]
+ -[ACAccount(ICAccountAdditions) ic_loadAgeCategoryWithTimeout:completion:]
+ -[ICDefaults cachedAgeCategoryByDSID]
+ -[ICDefaults setCachedAgeCategory:forDSID:]
+ -[ICDefaults setCachedAgeCategoryByDSID:]
+ -[ICMusicSubscriptionStatus ageCategory]
+ -[ICMusicSubscriptionStatus initWithResponseDictionary:ageCategory:]
+ -[ICMusicSubscriptionStatusRequestOperation _performSubscriptionStatusURLRequestAndAgeCategoryLoadWithRequestContext:subscriptionStatusURL:completion:]
+ -[ICMusicSubscriptionStatusRequestOperation _performSubscriptionStatusURLRequestWithRequestContext:subscriptionStatusURL:ageCategory:allowsAuthentication:completion:]
+ -[ICMusicSubscriptionStatusResponse initWithPropertyListRepresentation:ageCategory:]
+ -[ICMusicSubscriptionStatusResponse initWithResponseDictionary:expirationDate:ageCategory:]
+ -[ICMutableMusicSubscriptionStatus setAgeCategory:]
+ -[ICMutableUserIdentityProperties setAgeCategory:]
+ -[ICUserIdentityProperties ageCategory]
+ GCC_except_table2228
+ GCC_except_table2243
+ GCC_except_table2294
+ GCC_except_table2300
+ GCC_except_table2307
+ GCC_except_table2335
+ GCC_except_table2350
+ GCC_except_table2357
+ GCC_except_table2362
+ GCC_except_table2365
+ GCC_except_table2378
+ GCC_except_table2455
+ GCC_except_table2464
+ GCC_except_table2467
+ GCC_except_table2470
+ GCC_except_table2475
+ GCC_except_table2488
+ GCC_except_table2505
+ GCC_except_table2544
+ GCC_except_table2581
+ GCC_except_table2936
+ GCC_except_table2981
+ GCC_except_table3134
+ GCC_except_table3151
+ GCC_except_table3161
+ GCC_except_table3185
+ GCC_except_table3195
+ GCC_except_table3293
+ GCC_except_table3572
+ GCC_except_table3576
+ GCC_except_table3579
+ GCC_except_table3594
+ GCC_except_table3605
+ GCC_except_table3624
+ GCC_except_table3664
+ GCC_except_table3678
+ GCC_except_table3791
+ GCC_except_table3951
+ GCC_except_table4116
+ GCC_except_table4158
+ GCC_except_table4268
+ GCC_except_table4272
+ GCC_except_table4274
+ GCC_except_table4278
+ GCC_except_table4285
+ GCC_except_table4289
+ GCC_except_table4304
+ GCC_except_table4307
+ GCC_except_table4486
+ GCC_except_table4538
+ GCC_except_table4545
+ GCC_except_table4550
+ GCC_except_table4614
+ GCC_except_table4656
+ GCC_except_table4660
+ GCC_except_table4662
+ GCC_except_table4729
+ GCC_except_table4806
+ GCC_except_table4894
+ GCC_except_table4977
+ GCC_except_table5046
+ GCC_except_table5127
+ GCC_except_table5287
+ GCC_except_table5544
+ GCC_except_table5649
+ GCC_except_table5697
+ GCC_except_table5721
+ GCC_except_table5762
+ GCC_except_table5763
+ GCC_except_table5836
+ GCC_except_table5854
+ GCC_except_table6114
+ GCC_except_table6122
+ GCC_except_table6130
+ GCC_except_table6141
+ GCC_except_table6142
+ GCC_except_table6143
+ GCC_except_table6145
+ GCC_except_table6150
+ GCC_except_table6155
+ GCC_except_table6160
+ GCC_except_table6171
+ GCC_except_table6186
+ GCC_except_table6194
+ GCC_except_table6203
+ GCC_except_table6213
+ GCC_except_table6247
+ GCC_except_table6279
+ GCC_except_table6292
+ GCC_except_table6299
+ GCC_except_table6300
+ GCC_except_table6360
+ GCC_except_table6363
+ GCC_except_table6377
+ GCC_except_table6400
+ GCC_except_table6438
+ GCC_except_table6441
+ GCC_except_table6542
+ GCC_except_table6766
+ GCC_except_table6940
+ GCC_except_table6944
+ GCC_except_table6946
+ GCC_except_table6973
+ GCC_except_table7019
+ GCC_except_table7193
+ GCC_except_table7325
+ GCC_except_table7445
+ GCC_except_table7457
+ GCC_except_table7480
+ GCC_except_table7558
+ GCC_except_table7573
+ GCC_except_table7596
+ GCC_except_table7607
+ GCC_except_table7651
+ GCC_except_table7652
+ GCC_except_table7653
+ GCC_except_table7654
+ GCC_except_table7655
+ GCC_except_table7696
+ GCC_except_table7714
+ GCC_except_table7766
+ GCC_except_table7769
+ GCC_except_table7785
+ GCC_except_table7833
+ GCC_except_table7935
+ GCC_except_table7968
+ GCC_except_table8026
+ GCC_except_table8027
+ GCC_except_table8040
+ GCC_except_table8469
+ GCC_except_table8473
+ GCC_except_table8477
+ GCC_except_table8499
+ GCC_except_table8506
+ GCC_except_table8517
+ GCC_except_table8522
+ GCC_except_table8557
+ GCC_except_table8560
+ GCC_except_table8631
+ GCC_except_table8676
+ GCC_except_table8724
+ GCC_except_table8753
+ GCC_except_table8758
+ GCC_except_table8760
+ GCC_except_table8762
+ GCC_except_table8794
+ GCC_except_table8926
+ GCC_except_table8934
+ GCC_except_table8939
+ GCC_except_table8954
+ GCC_except_table8962
+ GCC_except_table9006
+ GCC_except_table9155
+ GCC_except_table9159
+ GCC_except_table9161
+ GCC_except_table9199
+ GCC_except_table9202
+ GCC_except_table9209
+ GCC_except_table9212
+ GCC_except_table9460
+ GCC_except_table9470
+ GCC_except_table9528
+ GCC_except_table9615
+ GCC_except_table9620
+ GCC_except_table9862
+ _OBJC_CLASS_$_AMSAccountCachedServerData
+ _OBJC_CLASS_$_AMSAccountIdentity
+ _OBJC_IVAR_$_ICMusicSubscriptionStatus._ageCategory
+ _OBJC_IVAR_$_ICUserIdentityProperties._ageCategory
+ __OBJC_$_CLASS_METHODS_ICMusicSubscriptionStatusRequestOperation
+ ___118-[ICMusicSubscriptionStatusController setSubscriptionStatusFromResponsePayload:forUserIdentity:withCompletionHandler:]_block_invoke_3
+ ___151-[ICMusicSubscriptionStatusRequestOperation _performSubscriptionStatusURLRequestAndAgeCategoryLoadWithRequestContext:subscriptionStatusURL:completion:]_block_invoke
+ ___151-[ICMusicSubscriptionStatusRequestOperation _performSubscriptionStatusURLRequestAndAgeCategoryLoadWithRequestContext:subscriptionStatusURL:completion:]_block_invoke_2
+ ___166-[ICMusicSubscriptionStatusRequestOperation _performSubscriptionStatusURLRequestWithRequestContext:subscriptionStatusURL:ageCategory:allowsAuthentication:completion:]_block_invoke
+ ___74-[ACAccount(ICAccountAdditions) ic_loadAgeCategoryWithTimeout:completion:]_block_invoke
+ ___74-[ACAccount(ICAccountAdditions) ic_loadAgeCategoryWithTimeout:completion:]_block_invoke_2
+ ___74-[ACAccount(ICAccountAdditions) ic_loadAgeCategoryWithTimeout:completion:]_block_invoke_3
+ ___74-[ACAccount(ICAccountAdditions) ic_loadAgeCategoryWithTimeout:completion:]_block_invoke_4
+ ___89+[ICMusicSubscriptionStatusRequestOperation loadAgeCategoryForRequestContext:completion:]_block_invoke
+ ___block_descriptor_100_e8_32s40s48s56s64s72bs80bs_e58_v32?0"ICMusicSubscriptionStatusResponse"8q16"NSError"24ls32l8s40l8s48l8s56l8s64l8s72l8s80l8
+ ___block_descriptor_32_e50_v24?0"<AMSAccountCachedServerBool>"8"NSError"16l
+ ___block_descriptor_40_e8_32s_e50_v24?0"<AMSAccountCachedServerBool>"8"NSError"16ls32l8
+ ___block_descriptor_48_e8_32bs_e55_v24?0"ICMusicSubscriptionStatusResponse"8"NSError"16ls32l8
+ ___block_descriptor_48_e8_32s40bs_e20_v24?0q8"NSError"16ls40l8s32l8
+ ___block_descriptor_48_e8_32s40s_e20_"AMSPromise"16?0Q8ls32l8s40l8
+ ___block_descriptor_64_e8_32s40s48s56bs_e8_v16?0q8ls32l8s40l8s48l8s56l8
+ ___block_descriptor_72_e8_32s40s48s56bs_e20_v20?0B8"NSError"12ls32l8s56l8s40l8s48l8
+ ___block_descriptor_73_e8_32s40s48s56bs_e35_v24?0"ICURLResponse"8"NSError"16ls32l8s40l8s56l8s48l8
- -[ICDefaults cachedU18MinorAccountStatus]
- -[ICDefaults setCachedU18MinorAccountStatus:]
- -[ICMusicSubscriptionStatusRequestOperation _performSubscriptionStatusURLRequestWithRequestContext:subscriptionStatusURL:allowsAuthentication:completion:]
- -[ICMutableMusicSubscriptionStatus setMinorAccountHolder:]
- -[ICMutableUserIdentityProperties setU18MinorAccount:]
- -[ICUserProfileStore _loadHomeMemberRestrictionsIfNeededForStoreUpdate:]
- -[ICUserProfileStore allowsExplicitContentForHomeMemberIdentifier:]
- GCC_except_table2226
- GCC_except_table2241
- GCC_except_table2290
- GCC_except_table2298
- GCC_except_table2305
- GCC_except_table2333
- GCC_except_table2348
- GCC_except_table2353
- GCC_except_table2360
- GCC_except_table2363
- GCC_except_table2376
- GCC_except_table2453
- GCC_except_table2462
- GCC_except_table2465
- GCC_except_table2468
- GCC_except_table2471
- GCC_except_table2484
- GCC_except_table2503
- GCC_except_table2542
- GCC_except_table2573
- GCC_except_table2933
- GCC_except_table2978
- GCC_except_table3126
- GCC_except_table3143
- GCC_except_table3153
- GCC_except_table3177
- GCC_except_table3187
- GCC_except_table3285
- GCC_except_table3564
- GCC_except_table3568
- GCC_except_table3571
- GCC_except_table3586
- GCC_except_table3597
- GCC_except_table3616
- GCC_except_table3656
- GCC_except_table3670
- GCC_except_table3783
- GCC_except_table3943
- GCC_except_table4108
- GCC_except_table4150
- GCC_except_table4250
- GCC_except_table4260
- GCC_except_table4262
- GCC_except_table4264
- GCC_except_table4277
- GCC_except_table4281
- GCC_except_table4296
- GCC_except_table4299
- GCC_except_table4478
- GCC_except_table4530
- GCC_except_table4534
- GCC_except_table4537
- GCC_except_table4606
- GCC_except_table4648
- GCC_except_table4652
- GCC_except_table4654
- GCC_except_table4721
- GCC_except_table4798
- GCC_except_table4886
- GCC_except_table4969
- GCC_except_table5038
- GCC_except_table5119
- GCC_except_table5279
- GCC_except_table5536
- GCC_except_table5643
- GCC_except_table5691
- GCC_except_table5715
- GCC_except_table5756
- GCC_except_table5757
- GCC_except_table5830
- GCC_except_table5848
- GCC_except_table6108
- GCC_except_table6116
- GCC_except_table6124
- GCC_except_table6135
- GCC_except_table6136
- GCC_except_table6137
- GCC_except_table6138
- GCC_except_table6139
- GCC_except_table6149
- GCC_except_table6154
- GCC_except_table6165
- GCC_except_table6180
- GCC_except_table6182
- GCC_except_table6197
- GCC_except_table6207
- GCC_except_table6241
- GCC_except_table6273
- GCC_except_table6286
- GCC_except_table6293
- GCC_except_table6294
- GCC_except_table6354
- GCC_except_table6357
- GCC_except_table6371
- GCC_except_table6394
- GCC_except_table6399
- GCC_except_table6408
- GCC_except_table6536
- GCC_except_table6752
- GCC_except_table6933
- GCC_except_table6937
- GCC_except_table6939
- GCC_except_table6966
- GCC_except_table7012
- GCC_except_table7186
- GCC_except_table7318
- GCC_except_table7438
- GCC_except_table7450
- GCC_except_table7473
- GCC_except_table7551
- GCC_except_table7566
- GCC_except_table7589
- GCC_except_table7600
- GCC_except_table7644
- GCC_except_table7645
- GCC_except_table7646
- GCC_except_table7647
- GCC_except_table7648
- GCC_except_table7689
- GCC_except_table7707
- GCC_except_table7759
- GCC_except_table7762
- GCC_except_table7771
- GCC_except_table7825
- GCC_except_table7927
- GCC_except_table7960
- GCC_except_table8018
- GCC_except_table8019
- GCC_except_table8032
- GCC_except_table8455
- GCC_except_table8459
- GCC_except_table8463
- GCC_except_table8485
- GCC_except_table8492
- GCC_except_table8503
- GCC_except_table8508
- GCC_except_table8543
- GCC_except_table8546
- GCC_except_table8617
- GCC_except_table8662
- GCC_except_table8710
- GCC_except_table8739
- GCC_except_table8744
- GCC_except_table8746
- GCC_except_table8748
- GCC_except_table8780
- GCC_except_table8912
- GCC_except_table8920
- GCC_except_table8925
- GCC_except_table8940
- GCC_except_table8948
- GCC_except_table8992
- GCC_except_table9141
- GCC_except_table9145
- GCC_except_table9147
- GCC_except_table9185
- GCC_except_table9188
- GCC_except_table9195
- GCC_except_table9198
- GCC_except_table9446
- GCC_except_table9456
- GCC_except_table9514
- GCC_except_table9601
- GCC_except_table9606
- GCC_except_table9846
- _ICUserProfileStoreHomeMemberRestrictionsDidChangeNotification
- _OBJC_IVAR_$_ICMusicSubscriptionStatus._isMinorAccountHolder
- _OBJC_IVAR_$_ICUserIdentityProperties._u18MinorAccount
- _OBJC_IVAR_$_ICUserProfileStore._allowsExplicitContentByHomeMemberIdentifier
- _OBJC_IVAR_$_ICUserProfileStore._hasRequestedHomeMemberRestrictions
- _OBJC_IVAR_$_ICUserProfileStore._homeMemberRestrictionsFetchGeneration
- _OBJC_IVAR_$_ICUserProfileStore._lastHomeMemberRestrictionsFetchFailed
- ___154-[ICMusicSubscriptionStatusRequestOperation _performSubscriptionStatusURLRequestWithRequestContext:subscriptionStatusURL:allowsAuthentication:completion:]_block_invoke
- ___block_descriptor_100_e8_32s40s48s56s64s72bs80bs_e55_v24?0"ICMusicSubscriptionStatusResponse"8"NSError"16ls32l8s40l8s48l8s56l8s64l8s72l8s80l8
- ___block_descriptor_65_e8_32s40s48s56bs_e35_v24?0"ICURLResponse"8"NSError"16ls32l8s40l8s56l8s48l8
CStrings:
+ "<%@ %p statusType:%@, matchEnabled=%@, carrierBundlingStatusType:%@, reasonType:%@, sourceType:%@%@, capabilities:%@, ageCategory:%ld, eligibleOffers:[%@], isAutoRenewEnabled:%@, isInFreePeriod:%@, isInFreeTrial:%@, isEligibleForFreeTrial:%@, initialPurchaseTimestamp:%@, serviceBeginsTimestamp:%@, studentExpirationDate:%@, studentVerifier:%@, studentVerificationId:%@, partner:%@>"
+ "@\"AMSPromise\"16@?0Q8"
+ "Caching age category %ld for account %{public}@"
+ "Failed to load age category values from account %{public}@. err=%{public}@ error=%{public}@"
+ "ICDefaultsKeyCachedAgeCategoryByDSID"
+ "Not loading age category because there is no store account for %{public}@. err=%{public}@"
+ "ageCategory"
+ "v24@?0@\"<AMSAccountCachedServerBool>\"8@\"NSError\"16"
+ "v24@?0q8@\"NSError\"16"
+ "v32@?0@\"ICMusicSubscriptionStatusResponse\"8q16@\"NSError\"24"
- "<%@ %p statusType:%@, matchEnabled=%@, carrierBundlingStatusType:%@, reasonType:%@, sourceType:%@%@, capabilities:%@, eligibleOffers:[%@], isAutoRenewEnabled:%@, isInFreePeriod:%@, isInFreeTrial:%@, isEligibleForFreeTrial:%@, initialPurchaseTimestamp:%@, serviceBeginsTimestamp:%@, studentExpirationDate:%@, studentVerifier:%@, studentVerificationId:%@, partner:%@>"
- "ICDefaultsKeyCachedU18MinorAccountStatus"
- "ICUserProfileStoreHomeMemberRestrictionsDidChangeNotification"
- "isMinorAccountHolder"
- "u18MinorAccount"
```
