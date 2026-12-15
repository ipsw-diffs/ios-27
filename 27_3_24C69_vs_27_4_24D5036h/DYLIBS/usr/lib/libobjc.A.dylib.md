## libobjc.A.dylib

> `/usr/lib/libobjc.A.dylib`

```diff

-973.2.0.0.0
-  __TEXT.__text: 0x3cae0
+973.4.0.0.0
+  __TEXT.__text: 0x3cad0
   __TEXT.__lazy_helpers: 0xa8
   __TEXT.__objc_methlist: 0x5ec
   __TEXT.__const: 0x4130
Functions:
~ _objc_retainAutoreleasedReturnValue : 168 -> 164
~ __objc_rootAllocWithZone : 332 -> 320
~ _objc_release_full : 220 -> 216
~ -[NSObject init] : 4 -> 8
~ _objc_autoreleasePoolPop : 412 -> 424
~ __ZN11objc_object9changeIsaEP10objc_class : 496 -> 500
~ __ZN19AutoreleasePoolPage12releaseUntilEPP11objc_object : 312 -> 308
~ _class_createInstance : 332 -> 320
~ _objc_autoreleaseReturnValue : 336 -> 332
~ -[NSObject dealloc] : 4 -> 8
~ -[NSObject isKindOfClass:] : 144 -> 140
~ __ZL35realizeAndInitializeIfNeeded_lockedP11objc_objectP10objc_classb : 200 -> 204
~ __ZN7cache_t6insertEP13objc_selectorPFvvEP11objc_object : 564 -> 576
~ __ZL11fetch_cacheb : 268 -> 272
~ _objc_loadWeakRetained : 676 -> 688
~ __objc_rootDealloc : 96 -> 100
~ _objc_alloc_init : 92 -> 88
~ _weak_register_no_lock : 404 -> 408
~ _objc_storeWeak : 588 -> 600
~ __ZN12locker_mixinIN9lockdebug10lock_mixinI16objc_lock_base_tEEE8lockWithERS3_ : 204 -> 208
~ __ZL23callSetWeaklyReferencedP11objc_object : 324 -> 320
~ __ZN13list_array_ttIm15protocol_list_t6RawPtrE12iteratorImplILb0EE14skipEmptyListsEv : 580 -> 584
~ -[NSObject class] : 4 -> 16
~ __ZL34protocol_conformsToProtocol_nolockP10protocol_tS0_ : 228 -> 232
~ _objc_loadWeak : 68 -> 64
~ _class_getName : 36 -> 24
~ __ZNK10class_rw_t2roEv : 144 -> 140
~ _lookupMethodInClassAndLoadCache : 312 -> 316
~ _objc_opt_respondsToSelector : 216 -> 212
~ _class_respondsToSelector_inst : 264 -> 268
~ -[NSObject isProxy] : 20 -> 16
~ _lookUpImpOrForwardTryCache : 280 -> 284
~ _objc_copyWeak : 76 -> 88
~ __ZL15append_referrerP12weak_entry_tPP11objc_object : 392 -> 396
~ _objc_destroyWeak : 276 -> 272
~ _weak_clear_no_lock : 400 -> 404
~ -[NSObject hash] : 8 -> 4
~ _objc_getProperty : 232 -> 220
~ __ZL14_mapStrIsEqualP11_NXMapTablePKvS2_ : 120 -> 116
~ _objc_lookUpClass : 24 -> 12
~ ___getPreoptimizedClass_block_invoke : 32 -> 28
~ __ZL18__sel_registerNamePKcbb : 380 -> 384
~ _objc_allocWithZone : 48 -> 44
~ _object_getMethodImplementation : 460 -> 448
~ -[NSObject respondsToSelector:] : 88 -> 84
~ _object_getClassName : 216 -> 204
~ _objc_opt_new : 112 -> 108
~ +[NSObject class] : 4 -> 8
~ _objc_opt_class : 204 -> 200
~ _class_getMethodImplementation : 256 -> 260
~ __ZN4objc12DenseMapBaseINS_8DenseMapI12DisguisedPtrIK11objc_objectEmN12_GLOBAL__N_125RefcountMapValuePurgeableENS_12DenseMapInfoIS5_EENS_6detail12DenseMapPairIS5_mEEEES5_mS7_S9_SC_E20InsertIntoBucketImplIS5_EEPSC_RKS5_RKT_SG_ : 204 -> 200
~ __ZNK11objc_object14sidetable_lockEv : 64 -> 68
~ -[NSObject methodForSelector:] : 80 -> 92
~ +[NSObject instanceMethodForSelector:] : 60 -> 64
~ _objc_storeWeakOrNil : 600 -> 596
~ _method_getImplementation : 68 -> 72
~ __ZN4objc12DenseMapBaseINS_8DenseMapI12DisguisedPtrIK11objc_objectEmN12_GLOBAL__N_125RefcountMapValuePurgeableENS_12DenseMapInfoIS5_EENS_6detail12DenseMapPairIS5_mEEEES5_mS7_S9_SC_EixEOS5_ : 104 -> 100
~ _objc_setProperty_atomic : 260 -> 264
~ _objc_opt_isKindOfClass : 296 -> 292
~ _objc_setProperty_nonatomic : 136 -> 140
~ __ZNK11objc_object16sidetable_unlockEv : 68 -> 64
~ __ZN4objc12DenseMapBaseINS_8DenseMapIPKcNS_6detail13DenseSetEmptyENS_17DenseMapValueInfoIS5_EENS_12DenseMapInfoIS3_EENS4_12DenseSetPairIS3_EEEES3_S5_S7_S9_SB_E11try_emplaceIJRS5_EEENSt3__14pairINS_16DenseMapIteratorIS3_S5_S7_S9_SB_Lb0EEEbEERKS3_DpOT_ : 320 -> 324
~ -[NSObject isMemberOfClass:] : 60 -> 56
~ _class_getInstanceMethod : 304 -> 308
~ -[NSObject retain] : 4 -> 16
~ __Z18protocol_getMethodP10protocol_tP13objc_selectorbbb : 316 -> 304
~ -[NSObject release] : 4 -> 16
~ __ZL26_objc_exception_destructorPv : 120 -> 124
~ -[NSObject allowsWeakReference] : 48 -> 44
~ __ZNK4objc12DenseMapBaseINS_8DenseMapIPKcNS_6detail13DenseSetEmptyENS_17DenseMapValueInfoIS5_EENS_12DenseMapInfoIS3_EENS4_12DenseSetPairIS3_EEEES3_S5_S7_S9_SB_E15LookupBucketForIS3_EEbRKT_RPKSB_ : 312 -> 316
~ -[NSObject _isDeallocating] : 44 -> 40
~ _class_getInstanceSize : 112 -> 116
~ -[NSObject performSelector:] : 80 -> 92
~ __ZNK13list_array_ttI10property_t15property_list_t6RawPtrE5beginEv : 524 -> 528
~ __ZN7cache_t15allocateBucketsEj : 100 -> 112
~ +[NSObject isMemberOfClass:] : 28 -> 32
~ __objc_rootTryRetain : 144 -> 156
~ __ZN15entsize_list_ttI10property_t15property_list_tLj0E18PointerModifierNopE3endEv : 72 -> 76
~ __ZNK17class_data_bits_t7safe_roIL14Authentication0EEEPK10class_ro_tv : 168 -> 180
~ _map_images_nolock : 8392 -> 8380
~ __ZNK11header_info9classlistEPm : 140 -> 152
~ __ZL24hasSignedClassROPointersPK14mach_header_64P29_dyld_section_location_info_s : 100 -> 88
~ __ZL12allocBucketsj : 96 -> 92
~ __ZL9protocolsv : 200 -> 188
~ __ZNK11header_info9nlclslistEPm : 148 -> 144
~ ____ZN10objc_class34setDisallowPreoptCachesRecursivelyEPKc_block_invoke : 292 -> 280
~ _objc_opt_self : 48 -> 44
~ __ZNK10class_rw_t7methodsEv : 292 -> 296
~ __ZN7cache_t26maybeConvertToPreoptimizedEv : 364 -> 360
~ __ZN23tls_autoptr_direct_implI18_objc_pthread_dataL7tls_key0EE5dtor_EPv : 152 -> 156
~ __ZN11objc_object17sidetable_releaseEbb : 312 -> 308
~ __ZN4objc12DenseMapBaseINS_8DenseMapIPKcNS_6detail13DenseSetEmptyENS_17DenseMapValueInfoIS5_EENS_12DenseMapInfoIS3_EENS4_12DenseSetPairIS3_EEEES3_S5_S7_S9_SB_E4findES3_ : 132 -> 136
~ __ZN11objc_object21rootRelease_underflowEb : 616 -> 612
~ __ZL11getProtocolPKc : 140 -> 144
~ -[NSObject performSelector:withObject:] : 108 -> 104
~ +[NSObject respondsToSelector:] : 24 -> 28
~ _objc_moveWeak : 276 -> 288
~ __ZL23_collecting_in_criticalv : 564 -> 568
~ _objc_initWeakOrNil : 584 -> 580
~ ____ZL25_method_setImplementationP10objc_classP8method_tPFvvE_block_invoke : 16 -> 20
~ __ZNK7cache_t11shouldFlushEP13objc_selectorPFvvE : 184 -> 180
~ _objc_getProtocol : 188 -> 192
~ _NXMapInsertWithHash : 436 -> 432
~ __ZN4objc20UnattachedCategories11addForClassE21locstamped_category_tP10objc_class : 616 -> 620
~ __ZNK11header_info7catlistEPm : 148 -> 144
~ __category_getLoadMethod : 1668 -> 1672
~ __ZN4objc12DenseMapBaseINS_8DenseMapI12DisguisedPtrIK11objc_objectEmN12_GLOBAL__N_125RefcountMapValuePurgeableENS_12DenseMapInfoIS5_EENS_6detail12DenseMapPairIS5_mEEEES5_mS7_S9_SC_E7compactEv : 176 -> 172
~ __ZN4objc12DenseMapBaseINS_8DenseMapI12DisguisedPtrI10objc_classENS_13category_listENS_17DenseMapValueInfoIS5_EENS_12DenseMapInfoIS4_EENS_6detail12DenseMapPairIS4_S5_EEEES4_S5_S7_S9_SC_E7compactEv : 336 -> 340
~ __ZN4objc12DenseMapBaseINS_8DenseMapI12DisguisedPtrIK11objc_objectEmN12_GLOBAL__N_125RefcountMapValuePurgeableENS_12DenseMapInfoIS5_EENS_6detail12DenseMapPairIS5_mEEEES5_mS7_S9_SC_E4growEj : 504 -> 500
~ ____class_setCustomDeallocInitiation_block_invoke : 24 -> 28
~ -[NSObject forwardingTargetForSelector:] : 12 -> 8
~ __ZL10addMethodsP10objc_classPKP13objc_selectorPKPFvvEPPKcjbPj : 724 -> 728
~ -[NSObject self] : 12 -> 8
~ _class_addMethodsBulk : 324 -> 328
~ __ZN11objc_object19sidetable_tryRetainEv : 124 -> 136
~ __objc_beginClassEnumeration : 476 -> 464
~ _objc_claimAutoreleasedReturnValue : 140 -> 136
~ __ZN4objc8DenseMapIPKcNS_6detail13DenseSetEmptyENS_17DenseMapValueInfoIS4_EENS_12DenseMapInfoIS2_EENS3_12DenseSetPairIS2_EEE4growEj : 528 -> 532
~ __ZL12_NXMapRehashP11_NXMapTable : 244 -> 240
~ __ZL27namedClassTableHashCallbackP11_NXMapTablePKv : 16 -> 20
~ -[NSObject isFault] : 12 -> 8
~ _object_dispose : 76 -> 80
~ -[NSObject debugDescription] : 12 -> 24
~ _object_setInstanceVariableWithStrongDefault : 196 -> 184
~ __ZN19AutoreleasePoolPage12popPageDebugEPvPS_PP11objc_object : 276 -> 272
~ _protocol_getProperty : 244 -> 232
~ __objc_deallocOnMainThreadHelper : 20 -> 16
~ _objc_removeAssociatedObjects : 36 -> 40
~ _NXMapKeyCopyingInsert : 268 -> 264
~ __ZL14nonMetaClassesv : 192 -> 196
~ __ZL11_mapPtrHashP11_NXMapTablePKv : 20 -> 16
~ _class_getVersion : 180 -> 168
~ _NXMapInsert : 112 -> 108
~ _class_getSuperclass : 64 -> 68
~ __ZN19AutoreleasePoolPage18autoreleaseNewPageEP11objc_object : 108 -> 104
~ _method_getName : 200 -> 204
~ -[NSObject performSelector:withObject:withObject:] : 108 -> 104
~ ____ZL33objc_copyRealizedClassList_nolockPj_block_invoke.38 : 28 -> 32
~ ___getSharedCachePreoptimizedProtocol_block_invoke : 64 -> 60
~ sub_18043329c -> sub_1804332a8 : 8 -> 12
~ __ZL10_mapNoFreeP11_NXMapTablePvS1_ : 12 -> 8
~ _class_copyImpCache : 528 -> 544
~ _objc_weak_error : 16 -> 4
~ __ZL13weakTableScanv : 356 -> 352
~ _objc_autoreleaseNoPool : 16 -> 4
~ _objc_autoreleasePoolInvalid : 12 -> 8
~ __ZNK11objc_object21sidetable_retainCountEv : 232 -> 220
~ -[__NSUnrecognizedTaggedPointer autorelease] : 4 -> 16
~ +[NSObject forwardInvocation:] : 88 -> 92
~ -[NSObject forwardInvocation:] : 96 -> 92
~ +[NSObject description] : 8 -> 12
~ -[NSObject description] : 12 -> 8
~ __ZNK19AutoreleasePoolPage6bustedIPFvPKczEEEvT_ : 148 -> 152
~ ___copy_helper_block_e8_32c48_ZTSKZ35getPreoptimizedClassesWithMetaClassE3$_0 : 20 -> 16
~ ___destroy_helper_block_e8_32 : 4 -> 8
~ __ZN7cache_t9bad_cacheEP11objc_objectP13objc_selector : 240 -> 236
~ __ZL22defaultBadAllocHandlerP10objc_class : 36 -> 40
~ __ZL18startWeakTableScanv : 132 -> 128
~ +[NSObject doesNotRecognizeSelector:] : 80 -> 68
~ -[NSObject doesNotRecognizeSelector:] : 80 -> 76
~ +[NSObject methodSignatureForSelector:] : 24 -> 28
```
