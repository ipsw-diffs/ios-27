## MobileSafariUI

> `/System/Library/PrivateFrameworks/MobileSafariUI.framework/MobileSafariUI`

```diff

-626.1.17.10.7
-  __TEXT.__text: 0x33510c
-  __TEXT.__objc_methlist: 0x2608c
-  __TEXT.__const: 0x9fc0
-  __TEXT.__gcc_except_tab: 0x20748
-  __TEXT.__cstring: 0x11c04
+626.2.3.10.3
+  __TEXT.__text: 0x3396b8
+  __TEXT.__objc_methlist: 0x262a4
+  __TEXT.__const: 0x9fe0
+  __TEXT.__gcc_except_tab: 0x20b40
+  __TEXT.__cstring: 0x11c54
   __TEXT.__dlopen_cstrs: 0x7e6
-  __TEXT.__oslogstring: 0xba7f
+  __TEXT.__oslogstring: 0xba9f
   __TEXT.__ustring: 0x1222
   __TEXT.__swift5_typeref: 0x7b8b
-  __TEXT.__constg_swiftt: 0x2ba8
-  __TEXT.__swift5_reflstr: 0x1c8b
-  __TEXT.__swift5_fieldmd: 0x1758
+  __TEXT.__constg_swiftt: 0x2be0
+  __TEXT.__swift5_reflstr: 0x1cab
+  __TEXT.__swift5_fieldmd: 0x1770
   __TEXT.__swift5_builtin: 0x1e0
   __TEXT.__swift5_assocty: 0xee8
-  __TEXT.__swift5_capture: 0x256c
+  __TEXT.__swift5_capture: 0x255c
   __TEXT.__swift5_proto: 0x59c
   __TEXT.__swift5_types: 0x234
   __TEXT.__swift_as_entry: 0x32c

   __TEXT.__swift_as_cont: 0x4a0
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_protos: 0x1c
-  __TEXT.__unwind_info: 0x11c00
+  __TEXT.__unwind_info: 0x11dd8
   __TEXT.__eh_frame: 0x57b0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x9df8
+  __DATA_CONST.__const: 0x9f10
   __DATA_CONST.__objc_classlist: 0xa60
   __DATA_CONST.__objc_catlist: 0xb0
-  __DATA_CONST.__objc_protolist: 0xc38
+  __DATA_CONST.__objc_protolist: 0xc48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x19580
-  __DATA_CONST.__objc_protorefs: 0x208
+  __DATA_CONST.__objc_selrefs: 0x197c8
+  __DATA_CONST.__objc_protorefs: 0x210
   __DATA_CONST.__objc_superrefs: 0x6a0
-  __DATA_CONST.__objc_arraydata: 0x3a0
-  __DATA_CONST.__got: 0x3bf0
-  __AUTH_CONST.__const: 0x9a80
-  __AUTH_CONST.__cfstring: 0xe140
-  __AUTH_CONST.__objc_const: 0x34d30
+  __DATA_CONST.__objc_arraydata: 0x3b8
+  __DATA_CONST.__got: 0x3c30
+  __AUTH_CONST.__const: 0x9af8
+  __AUTH_CONST.__cfstring: 0xe160
+  __AUTH_CONST.__objc_const: 0x35020
   __AUTH_CONST.__weak_auth_got: 0x18
-  __AUTH_CONST.__objc_intobj: 0x498
+  __AUTH_CONST.__objc_intobj: 0x4b0
   __AUTH_CONST.__objc_dictobj: 0x118
-  __AUTH_CONST.__objc_arrayobj: 0x2d0
+  __AUTH_CONST.__objc_arrayobj: 0x2e8
   __AUTH_CONST.__objc_doubleobj: 0x80
   __AUTH_CONST.__auth_got: 0x3360
   __AUTH.__objc_data: 0x3568
   __AUTH.__data: 0x1450
-  __DATA.__objc_ivar: 0x21d8
-  __DATA.__data: 0xae38
+  __DATA.__objc_ivar: 0x2208
+  __DATA.__data: 0xaf18
   __DATA.__objc_stublist: 0x10
-  __DATA.__bss: 0xa8d0
-  __DATA.__common: 0x660
-  __DATA_DIRTY.__objc_data: 0x46e0
-  __DATA_DIRTY.__data: 0x1598
+  __DATA.__bss: 0xa8e0
+  __DATA.__common: 0x668
+  __DATA_DIRTY.__objc_data: 0x4708
+  __DATA_DIRTY.__data: 0x15d8
   __DATA_DIRTY.__bss: 0xf20
   __DATA_DIRTY.__common: 0x48
   - /System/Library/Frameworks/Accounts.framework/Accounts

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 18024
-  Symbols:   24295
-  CStrings:  3445
+  Functions: 18105
+  Symbols:   24435
+  CStrings:  3448
 
Symbols:
+ -[Application _donateSearchEngineChoiceToBiome]
+ -[Application _handleNotifyMeWhenNotificationResponse:completionHandler:]
+ -[Application _isNotifyMeWhenNotificationResponse:]
+ -[BrowserController _focusSearchFieldAndUpdateSearchPopover]
+ -[BrowserController _installPopoverSearchAttachmentsPickerHandlers]
+ -[BrowserController _isAwaitingRotationBackFromSearchAttachmentsPicker]
+ -[BrowserController _restoreSearchFieldAfterSearchAttachmentsPickerOrWaitForRotation]
+ -[BrowserController _shouldHideBackForwardOnStartPage]
+ -[BrowserController notifyMeWhenBannerDidTapResume:]
+ -[BrowserController notifyMeWhenController:showBannerWithUserQuery:state:notifiedTimeString:nextCheckString:]
+ -[BrowserController searchAttachmentsController]
+ -[BrowserController searchFieldSupportsAttachments]
+ -[BrowserController submitSearchWithAttachmentsForQuery:]
+ -[BrowserController unifiedTabBarSubmitSearchFieldText:]
+ -[BrowserController updateBackForwardHiddenForCapsuleLayoutStyleAnimated:]
+ -[BrowserRootViewController _totalAdditionalLayoutHeightForBanners]
+ -[CapsuleNavigationBarViewController _configureSearchAttachmentsButton]
+ -[CapsuleNavigationBarViewController _shouldHandleDropSessionAsSearchAttachment:]
+ -[CapsuleNavigationBarViewController _updateCameraBarItemVisibility]
+ -[CapsuleNavigationBarViewController installSearchAttachmentsPickerHandlers]
+ -[CapsuleNavigationBarViewController presentingSearchAttachmentsPicker]
+ -[CapsuleNavigationBarViewController searchAttachmentsController]
+ -[CapsuleNavigationBarViewController submitSearchFieldText:]
+ -[CapsuleNavigationBarViewController supportsAttachments]
+ -[CapsuleNavigationBarViewController updateLeadingButtonHiddenAnimated:]
+ -[CatalogViewController _clearSearchAttachmentsForDismissalReason:]
+ -[CatalogViewController _hasSearchAttachments]
+ -[CatalogViewController _shouldHandleDropSessionAsSearchAttachment:]
+ -[CatalogViewController _shouldShowSearchPopover]
+ -[CatalogViewController _updatePlatterContentCollapse]
+ -[CatalogViewController dropInteraction:canHandleSession:]
+ -[CatalogViewController dropInteraction:performDrop:]
+ -[CatalogViewController dropInteraction:sessionDidUpdate:]
+ -[CatalogViewController multilineFieldHasAttachments:]
+ -[CatalogViewController searchAttachmentsDidChange]
+ -[CatalogViewController updateSearchPopoverPresentation]
+ -[CompletionGroupListing setShowsOnlyAsTypedSearchSuggestion:]
+ -[CompletionGroupListing showsOnlyAsTypedSearchSuggestion]
+ -[CompletionList _applyAsTypedOnlyRestrictionToListing:forQuery:]
+ -[CompletionList setShowsOnlyAsTypedSuggestion:]
+ -[CompletionList showsOnlyAsTypedSuggestion]
+ -[TabDocument _pageCanScrollAwayBannerOfHeight:]
+ -[TabDocument _setAppBannerAfterFirstPaint:]
+ -[TabDocument _setAppLinkBannerWhenPageHeightIsSettled:]
+ -[TabDocument _setAppLinkBannerWithSettledPageHeight:]
+ -[TabDocument beginWaitingForAttachmentSearchWithQuery:progress:]
+ -[TabDocument finishWaitingForAttachmentSearch]
+ -[TabDragDropInteractionController _dropSessionIsOverActiveTab:forTabView:]
+ -[TabDragDropInteractionController _shouldHandleDropSessionAsSearchAttachment:forTabView:]
+ -[UnifiedTabBar supportsAttachments]
+ GCC_except_table1001
+ GCC_except_table1009
+ GCC_except_table1013
+ GCC_except_table1016
+ GCC_except_table1019
+ GCC_except_table1041
+ GCC_except_table1048
+ GCC_except_table1064
+ GCC_except_table1067
+ GCC_except_table1074
+ GCC_except_table1076
+ GCC_except_table1081
+ GCC_except_table1087
+ GCC_except_table1092
+ GCC_except_table1093
+ GCC_except_table1096
+ GCC_except_table1098
+ GCC_except_table1099
+ GCC_except_table1100
+ GCC_except_table1101
+ GCC_except_table1106
+ GCC_except_table1109
+ GCC_except_table1115
+ GCC_except_table1128
+ GCC_except_table1133
+ GCC_except_table1160
+ GCC_except_table1169
+ GCC_except_table1176
+ GCC_except_table1180
+ GCC_except_table1182
+ GCC_except_table1186
+ GCC_except_table1187
+ GCC_except_table1191
+ GCC_except_table1198
+ GCC_except_table1199
+ GCC_except_table1200
+ GCC_except_table1205
+ GCC_except_table1209
+ GCC_except_table1210
+ GCC_except_table1215
+ GCC_except_table1237
+ GCC_except_table1239
+ GCC_except_table1244
+ GCC_except_table1246
+ GCC_except_table1250
+ GCC_except_table1254
+ GCC_except_table1269
+ GCC_except_table1277
+ GCC_except_table1282
+ GCC_except_table1285
+ GCC_except_table1289
+ GCC_except_table1291
+ GCC_except_table1293
+ GCC_except_table1305
+ GCC_except_table1306
+ GCC_except_table1310
+ GCC_except_table1314
+ GCC_except_table1317
+ GCC_except_table1329
+ GCC_except_table1331
+ GCC_except_table1340
+ GCC_except_table1349
+ GCC_except_table1355
+ GCC_except_table1357
+ GCC_except_table1359
+ GCC_except_table1360
+ GCC_except_table1370
+ GCC_except_table1373
+ GCC_except_table1378
+ GCC_except_table1388
+ GCC_except_table1394
+ GCC_except_table1399
+ GCC_except_table1401
+ GCC_except_table1407
+ GCC_except_table1424
+ GCC_except_table1425
+ GCC_except_table1426
+ GCC_except_table1427
+ GCC_except_table1428
+ GCC_except_table1430
+ GCC_except_table1431
+ GCC_except_table1432
+ GCC_except_table1433
+ GCC_except_table1434
+ GCC_except_table1435
+ GCC_except_table1437
+ GCC_except_table1438
+ GCC_except_table1439
+ GCC_except_table1440
+ GCC_except_table1441
+ GCC_except_table1442
+ GCC_except_table1443
+ GCC_except_table1445
+ GCC_except_table147
+ GCC_except_table1519
+ GCC_except_table154
+ GCC_except_table287
+ GCC_except_table312
+ GCC_except_table362
+ GCC_except_table370
+ GCC_except_table401
+ GCC_except_table402
+ GCC_except_table410
+ GCC_except_table427
+ GCC_except_table432
+ GCC_except_table440
+ GCC_except_table443
+ GCC_except_table462
+ GCC_except_table490
+ GCC_except_table492
+ GCC_except_table508
+ GCC_except_table516
+ GCC_except_table541
+ GCC_except_table545
+ GCC_except_table565
+ GCC_except_table569
+ GCC_except_table579
+ GCC_except_table588
+ GCC_except_table590
+ GCC_except_table592
+ GCC_except_table596
+ GCC_except_table599
+ GCC_except_table632
+ GCC_except_table641
+ GCC_except_table680
+ GCC_except_table695
+ GCC_except_table700
+ GCC_except_table702
+ GCC_except_table707
+ GCC_except_table714
+ GCC_except_table725
+ GCC_except_table770
+ GCC_except_table772
+ GCC_except_table786
+ GCC_except_table797
+ GCC_except_table802
+ GCC_except_table812
+ GCC_except_table816
+ GCC_except_table835
+ GCC_except_table842
+ GCC_except_table860
+ GCC_except_table861
+ GCC_except_table886
+ GCC_except_table889
+ GCC_except_table891
+ GCC_except_table906
+ GCC_except_table919
+ GCC_except_table920
+ GCC_except_table943
+ GCC_except_table953
+ GCC_except_table966
+ GCC_except_table971
+ GCC_except_table974
+ GCC_except_table975
+ GCC_except_table976
+ GCC_except_table978
+ GCC_except_table980
+ GCC_except_table983
+ GCC_except_table993
+ GCC_except_table999
+ _OBJC_CLASS_$_NSProgress
+ _OBJC_CLASS_$_SFSearchAttachmentsButton
+ _OBJC_CLASS_$_SFSearchAttachmentsController
+ _OBJC_CLASS_$_SFSearchAttachmentsDropLoader
+ _OBJC_CLASS_$_UIImagePickerController
+ _OBJC_CLASS_$_WBSNotifyMeWhenNotificationActionHandler
+ _OBJC_IVAR_$_BrowserController._interfaceOrientationWhenPresentingSearchAttachmentsPicker
+ _OBJC_IVAR_$_BrowserController._searchAttachmentsController
+ _OBJC_IVAR_$_BrowserController._searchAttachmentsPickerState
+ _OBJC_IVAR_$_CapsuleNavigationBarViewController._presentingSearchAttachmentsPicker
+ _OBJC_IVAR_$_CapsuleNavigationBarViewController._searchAttachmentsController
+ _OBJC_IVAR_$_CatalogViewController._awaitingCharacterAfterAttachmentRemoval
+ _OBJC_IVAR_$_CatalogViewController._showsOnlyAsTypedCompletion
+ _OBJC_IVAR_$_CompletionGroupListing._showsOnlyAsTypedSearchSuggestion
+ _OBJC_IVAR_$_CompletionList._showsOnlyAsTypedSuggestion
+ _OBJC_IVAR_$_TabDocument._appLinkBannerPendingSettledPageHeight
+ _OBJC_IVAR_$_TabDocument._pendingAttachmentSearchProgress
+ _OBJC_IVAR_$_TabDocument._pendingAttachmentSearchQuery
+ _WBSReaderLastUsedDateKey
+ _WBSSearchAttachmentsLastUsedDateKey
+ __OBJC_$_PROP_LIST_SFSearchAttachmentsManager
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_SFSearchAttachmentsManager
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_UnifiedTabBarSearchFieldSubmitting
+ __OBJC_$_PROTOCOL_METHOD_TYPES_SFSearchAttachmentsManager
+ __OBJC_$_PROTOCOL_METHOD_TYPES_UnifiedTabBarSearchFieldSubmitting
+ __OBJC_$_PROTOCOL_REFS_SFSearchAttachmentsManager
+ __OBJC_$_PROTOCOL_REFS_UnifiedTabBarSearchFieldSubmitting
+ __OBJC_LABEL_PROTOCOL_$_SFSearchAttachmentsManager
+ __OBJC_LABEL_PROTOCOL_$_UnifiedTabBarSearchFieldSubmitting
+ __OBJC_PROTOCOL_$_SFSearchAttachmentsManager
+ __OBJC_PROTOCOL_$_UnifiedTabBarSearchFieldSubmitting
+ __OBJC_PROTOCOL_REFERENCE_$_UnifiedTabBarSearchFieldSubmitting
+ ___47-[Application _donateSearchEngineChoiceToBiome]_block_invoke
+ ___47-[Application _donateSearchEngineChoiceToBiome]_block_invoke_2
+ ___48-[BrowserController searchAttachmentsController]_block_invoke
+ ___48-[BrowserController searchAttachmentsController]_block_invoke_2
+ ___52-[BrowserController notifyMeWhenBannerDidTapResume:]_block_invoke
+ ___53-[CatalogViewController dropInteraction:performDrop:]_block_invoke
+ ___53-[CatalogViewController dropInteraction:performDrop:]_block_invoke_2
+ ___54-[CapsuleNavigationBarRegistration updateBarAnimated:]_block_invoke_2
+ ___56-[BrowserController catalogViewControllerDidEndEditing:]_block_invoke
+ ___57-[BrowserController submitSearchWithAttachmentsForQuery:]_block_invoke
+ ___60-[BrowserController _focusSearchFieldAndUpdateSearchPopover]_block_invoke
+ ___64-[TabDragDropInteractionController dropInteraction:performDrop:]_block_invoke_3
+ ___65-[CompletionList _applyAsTypedOnlyRestrictionToListing:forQuery:]_block_invoke
+ ___66-[CapsuleNavigationBarViewController dropInteraction:performDrop:]_block_invoke_2
+ ___66-[CapsuleNavigationBarViewController dropInteraction:performDrop:]_block_invoke_3
+ ___67-[BrowserController _installPopoverSearchAttachmentsPickerHandlers]_block_invoke
+ ___67-[BrowserController _installPopoverSearchAttachmentsPickerHandlers]_block_invoke_2
+ ___67-[BrowserController _installPopoverSearchAttachmentsPickerHandlers]_block_invoke_3
+ ___67-[BrowserController _installPopoverSearchAttachmentsPickerHandlers]_block_invoke_4
+ ___71-[CapsuleNavigationBarViewController _configureSearchAttachmentsButton]_block_invoke
+ ___71-[CapsuleNavigationBarViewController _configureSearchAttachmentsButton]_block_invoke_2
+ ___71-[CapsuleNavigationBarViewController _configureSearchAttachmentsButton]_block_invoke_3
+ ___72-[CapsuleNavigationBarViewController updateLeadingButtonHiddenAnimated:]_block_invoke
+ ___74-[BrowserController rootViewControllerViewDidTransitionFromSize:animated:]_block_invoke_3
+ ___76-[CapsuleNavigationBarViewController installSearchAttachmentsPickerHandlers]_block_invoke
+ ___76-[CapsuleNavigationBarViewController installSearchAttachmentsPickerHandlers]_block_invoke_2
+ ___76-[CapsuleNavigationBarViewController installSearchAttachmentsPickerHandlers]_block_invoke_3
+ ___76-[CapsuleNavigationBarViewController installSearchAttachmentsPickerHandlers]_block_invoke_4
+ ___76-[CapsuleNavigationBarViewController installSearchAttachmentsPickerHandlers]_block_invoke_5
+ ___76-[CapsuleNavigationBarViewController installSearchAttachmentsPickerHandlers]_block_invoke_6
+ ___95-[BrowserController windowScene:didUpdateCoordinateSpace:interfaceOrientation:traitCollection:]_block_invoke
+ ___block_descriptor_40_e8_32w_e45_v16?0"<UIContextMenuInteractionAnimating>"8lw32l8
+ ___block_descriptor_40_ea8_32w_e23_"UIViewController"8?0lw32l8
+ ___block_descriptor_48_e8_32r40w_e5_v8?0lw40l8r32l8
+ ___block_descriptor_48_e8_32s40w_e17_v16?0"NSArray"8lw40l8s32l8
+ ___block_descriptor_48_ea8_32r40w_e5_v8?0lw40l8r32l8
+ ___block_descriptor_56_ea8_32s40w48w_e15_v16?0"NSURL"8lw40l8w48l8s32l8
+ ___block_descriptor_64_ea8_32r40r48r56w_e5_v8?0lw56l8r32l8r40l8r48l8
+ ___swift_closure_destructor.134Tm
+ ___swift_closure_destructor.203Tm
+ ___swift_closure_destructor.231Tm
+ ___swift_closure_destructor.243Tm
+ ___swift_closure_destructor.258Tm
+ __donateSearchEngineChoiceToBiome.donationQueue
+ __donateSearchEngineChoiceToBiome.onceToken
- -[Application _handleNotifyMeWhenNotificationResponse:]
- -[BrowserController _notifyMeWhenAutomationDeletedFromSettings:]
- -[BrowserController notifyMeWhenController:showBannerWithUserQuery:nextCheckString:timeNotified:]
- -[TabDocument _setAppBannerWhenPainted:]
- GCC_except_table1006
- GCC_except_table1014
- GCC_except_table1015
- GCC_except_table1022
- GCC_except_table1023
- GCC_except_table1024
- GCC_except_table1049
- GCC_except_table1057
- GCC_except_table1069
- GCC_except_table1077
- GCC_except_table1085
- GCC_except_table1088
- GCC_except_table1095
- GCC_except_table1097
- GCC_except_table1102
- GCC_except_table1108
- GCC_except_table1113
- GCC_except_table1117
- GCC_except_table1119
- GCC_except_table1120
- GCC_except_table1121
- GCC_except_table1122
- GCC_except_table1127
- GCC_except_table1130
- GCC_except_table1136
- GCC_except_table1149
- GCC_except_table1154
- GCC_except_table1156
- GCC_except_table1181
- GCC_except_table1190
- GCC_except_table1201
- GCC_except_table1203
- GCC_except_table1207
- GCC_except_table1218
- GCC_except_table1219
- GCC_except_table1220
- GCC_except_table1226
- GCC_except_table1229
- GCC_except_table1230
- GCC_except_table1231
- GCC_except_table1233
- GCC_except_table1236
- GCC_except_table1242
- GCC_except_table1258
- GCC_except_table1260
- GCC_except_table1265
- GCC_except_table1271
- GCC_except_table1279
- GCC_except_table1288
- GCC_except_table1296
- GCC_except_table1298
- GCC_except_table1303
- GCC_except_table1307
- GCC_except_table1313
- GCC_except_table1315
- GCC_except_table1327
- GCC_except_table1333
- GCC_except_table1334
- GCC_except_table1339
- GCC_except_table1351
- GCC_except_table1354
- GCC_except_table1358
- GCC_except_table1362
- GCC_except_table1371
- GCC_except_table1372
- GCC_except_table1377
- GCC_except_table1379
- GCC_except_table1381
- GCC_except_table1382
- GCC_except_table1410
- GCC_except_table1416
- GCC_except_table1417
- GCC_except_table1419
- GCC_except_table1421
- GCC_except_table1423
- GCC_except_table1497
- GCC_except_table171
- GCC_except_table175
- GCC_except_table265
- GCC_except_table284
- GCC_except_table326
- GCC_except_table403
- GCC_except_table418
- GCC_except_table419
- GCC_except_table425
- GCC_except_table429
- GCC_except_table438
- GCC_except_table444
- GCC_except_table445
- GCC_except_table458
- GCC_except_table461
- GCC_except_table467
- GCC_except_table485
- GCC_except_table505
- GCC_except_table510
- GCC_except_table517
- GCC_except_table546
- GCC_except_table550
- GCC_except_table555
- GCC_except_table559
- GCC_except_table589
- GCC_except_table603
- GCC_except_table604
- GCC_except_table613
- GCC_except_table614
- GCC_except_table649
- GCC_except_table651
- GCC_except_table655
- GCC_except_table659
- GCC_except_table706
- GCC_except_table720
- GCC_except_table734
- GCC_except_table737
- GCC_except_table743
- GCC_except_table760
- GCC_except_table771
- GCC_except_table775
- GCC_except_table790
- GCC_except_table844
- GCC_except_table881
- GCC_except_table894
- GCC_except_table895
- GCC_except_table900
- GCC_except_table903
- GCC_except_table905
- GCC_except_table910
- GCC_except_table917
- GCC_except_table928
- GCC_except_table941
- GCC_except_table948
- GCC_except_table949
- GCC_except_table979
- GCC_except_table987
- GCC_except_table995
- GCC_except_table996
- GCC_except_table997
- ___45-[StartPageController _resumeBrowsingSection]_block_invoke_10
- ___75+[TabMenuProvider menuForClusterWithID:title:tabCount:location:dataSource:]_block_invoke_9
- ___swift_closure_destructor.138Tm
- ___swift_closure_destructor.207Tm
- ___swift_closure_destructor.235Tm
- ___swift_closure_destructor.247Tm
- ___swift_closure_destructor.262Tm
CStrings:
+ "\"\xf0\xf02"
+ "AddSearchAttachmentsButton"
+ "Failed to resume automation: %{public}@"
+ "com.apple.mobilesafari.SearchEngineBiomeDonation"
+ "\xf0a\xf0\xf0\xe1\xc1\xf0\xf0\xf0\xf01\xf0a\x82\xf0Aq"
+ "\xf0\x83"
- "\"\xf0\xf0\""
- "\xf0A\xf0\xf0\xd1\xc1\xf0\xf0\xf0\xf01\xf0a\x82\xf0Aq"
- "\xf0s"
```
