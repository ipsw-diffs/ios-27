## WorkflowKit

> `/System/Library/PrivateFrameworks/WorkflowKit.framework/WorkflowKit`

```diff

-5206.0.6.502.0
-  __TEXT.__text: 0x780d1c
-  __TEXT.__objc_methlist: 0x2c52c
-  __TEXT.__const: 0x27530
+5301.0.1.0.0
+  __TEXT.__text: 0x782a3c
+  __TEXT.__objc_methlist: 0x2c7e4
+  __TEXT.__const: 0x27660
   __TEXT.__dlopen_cstrs: 0x10a5
-  __TEXT.__swift5_typeref: 0xe386
-  __TEXT.__cstring: 0x5c085
-  __TEXT.__oslogstring: 0x2580b
-  __TEXT.__constg_swiftt: 0xa25c
+  __TEXT.__swift5_typeref: 0xe5be
+  __TEXT.__cstring: 0x5bc7d
+  __TEXT.__oslogstring: 0x25bff
+  __TEXT.__constg_swiftt: 0xa298
   __TEXT.__swift5_reflstr: 0x6b28
-  __TEXT.__swift5_fieldmd: 0x83c8
+  __TEXT.__swift5_fieldmd: 0x83d8
   __TEXT.__swift5_builtin: 0x668
   __TEXT.__swift5_assocty: 0x23b0
   __TEXT.__swift5_proto: 0x1cb0
-  __TEXT.__swift5_types: 0xc24
-  __TEXT.__swift5_capture: 0x75ac
+  __TEXT.__swift5_types: 0xc28
+  __TEXT.__swift5_capture: 0x757c
   __TEXT.__swift5_protos: 0x158
-  __TEXT.__swift_as_entry: 0xc90
-  __TEXT.__swift_as_ret: 0xe24
+  __TEXT.__swift_as_entry: 0xc98
+  __TEXT.__swift_as_ret: 0xe28
   __TEXT.__swift_as_cont: 0x17b8
   __TEXT.__swift5_mpenum: 0xdc
   __TEXT.__gcc_except_tab: 0x4c5c
-  __TEXT.__ustring: 0x3c78
-  __TEXT.__unwind_info: 0x1d010
-  __TEXT.__eh_frame: 0x27d74
+  __TEXT.__ustring: 0x3d06
+  __TEXT.__unwind_info: 0x1d5c0
+  __TEXT.__eh_frame: 0x27efc
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0xf030
-  __DATA_CONST.__objc_classlist: 0x2478
+  __DATA_CONST.__const: 0xf090
+  __DATA_CONST.__objc_classlist: 0x2490
   __DATA_CONST.__objc_catlist: 0x3d8
-  __DATA_CONST.__objc_protolist: 0x6e0
+  __DATA_CONST.__objc_protolist: 0x6f0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x12ff0
-  __DATA_CONST.__objc_protorefs: 0x2b0
-  __DATA_CONST.__objc_superrefs: 0x1378
+  __DATA_CONST.__objc_selrefs: 0x130d0
+  __DATA_CONST.__objc_protorefs: 0x2c0
+  __DATA_CONST.__objc_superrefs: 0x1388
   __DATA_CONST.__objc_arraydata: 0x1568
-  __DATA_CONST.__got: 0x5e10
-  __AUTH_CONST.__const: 0x2fba0
-  __AUTH_CONST.__cfstring: 0x28f80
-  __AUTH_CONST.__objc_const: 0x55dd8
+  __DATA_CONST.__got: 0x5e38
+  __AUTH_CONST.__const: 0x2fa58
+  __AUTH_CONST.__cfstring: 0x29240
+  __AUTH_CONST.__objc_const: 0x56288
   __AUTH_CONST.__objc_dictobj: 0x4b0
   __AUTH_CONST.__objc_intobj: 0xff0
   __AUTH_CONST.__objc_arrayobj: 0x828
   __AUTH_CONST.__objc_doubleobj: 0x20
-  __AUTH_CONST.__auth_got: 0x55e8
-  __AUTH.__objc_data: 0x111d8
-  __AUTH.__data: 0x7908
-  __DATA.__objc_ivar: 0x212c
-  __DATA.__data: 0xde88
+  __AUTH_CONST.__auth_got: 0x5610
+  __AUTH.__objc_data: 0x11330
+  __AUTH.__data: 0x7928
+  __DATA.__objc_ivar: 0x2160
+  __DATA.__data: 0xe038
   __DATA.__bss: 0x32b30
   __DATA.__common: 0x2ec8
   __DATA_DIRTY.__objc_data: 0x8f50
-  __DATA_DIRTY.__data: 0xdb0
+  __DATA_DIRTY.__data: 0xdc0
   __DATA_DIRTY.__bss: 0x1a70
   __DATA_DIRTY.__common: 0x18
   - /System/Library/Frameworks/Accelerate.framework/Accelerate

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 45541
-  Symbols:   35182
-  CStrings:  12725
+  Functions: 45598
+  Symbols:   35298
+  CStrings:  12720
 
Symbols:
+ +[WFRemotelyCompletedAction supportsSecureCoding]
+ +[WFVolumeFileLocation locationWithSerializedRepresentation:]
+ +[WFVolumeFileLocation supportsSecureCoding]
+ +[WFWorkflowReference watchClockAppBundleIdentifierForAssociatedAppBundleIdentifier:actionIdentifiers:]
+ -[WFBackgroundShortcutRunner dispositionForRemoteExecutionAlert:]
+ -[WFBackgroundShortcutRunner presentAlertForRemotelyCompletedAction:completionHandler:]
+ -[WFBackgroundShortcutRunner remotelyCompletedAction]
+ -[WFBackgroundShortcutRunner setRemotelyCompletedAction:]
+ -[WFEnumerationParameter joinsMultipleValuesWithDisjunction]
+ -[WFFilePickerParameter editingWorkflowID]
+ -[WFFilePickerParameter fileValueForURL:]
+ -[WFFilePickerParameter initialDirectoryURL]
+ -[WFFilePickerParameter setEditingWorkflowID:]
+ -[WFFileValue initWithURL:fileLocation:workflowID:]
+ -[WFRemoteExecutionRunRequest acknowledgedAlert]
+ -[WFRemoteExecutionRunRequest setAcknowledgedAlert:]
+ -[WFRemotelyCompletedAction .cxx_destruct]
+ -[WFRemotelyCompletedAction actionIndex]
+ -[WFRemotelyCompletedAction alertButtonTitle]
+ -[WFRemotelyCompletedAction alertMessage]
+ -[WFRemotelyCompletedAction alertTitle]
+ -[WFRemotelyCompletedAction encodeWithCoder:]
+ -[WFRemotelyCompletedAction initWithActionIndex:output:alertTitle:alertMessage:alertButtonTitle:]
+ -[WFRemotelyCompletedAction initWithCoder:]
+ -[WFRemotelyCompletedAction output]
+ -[WFVolumeFileLocation .cxx_destruct]
+ -[WFVolumeFileLocation description]
+ -[WFVolumeFileLocation encodeWithCoder:]
+ -[WFVolumeFileLocation initWithCoder:]
+ -[WFVolumeFileLocation initWithVolumeUUID:volumeName:relativeSubpath:]
+ -[WFVolumeFileLocation isSupportedOnCurrentPlatform]
+ -[WFVolumeFileLocation resolveLocationWithError:]
+ -[WFVolumeFileLocation serializedRepresentation]
+ -[WFVolumeFileLocation shouldShowUsersDuringDisplay:]
+ -[WFVolumeFileLocation volumeName]
+ -[WFVolumeFileLocation volumeUUID]
+ -[WFWorkflowController firingTriggerIdentifier]
+ -[WFWorkflowController setFiringTriggerIdentifier:]
+ -[WFWorkflowControllerState remotelyCompletedAction]
+ -[WFWorkflowControllerState setRemotelyCompletedAction:]
+ -[WFWorkflowReference attributionIconWithDatabase:]
+ GCC_except_table10146
+ GCC_except_table10181
+ GCC_except_table10247
+ GCC_except_table10254
+ GCC_except_table10256
+ GCC_except_table10258
+ GCC_except_table10306
+ GCC_except_table10311
+ GCC_except_table10351
+ GCC_except_table10354
+ GCC_except_table10357
+ GCC_except_table10360
+ GCC_except_table10611
+ GCC_except_table10633
+ GCC_except_table10649
+ GCC_except_table10695
+ GCC_except_table10916
+ GCC_except_table10943
+ GCC_except_table10946
+ GCC_except_table10962
+ GCC_except_table11017
+ GCC_except_table11161
+ GCC_except_table11258
+ GCC_except_table11261
+ GCC_except_table11267
+ GCC_except_table11270
+ GCC_except_table11273
+ GCC_except_table11276
+ GCC_except_table11280
+ GCC_except_table11289
+ GCC_except_table11301
+ GCC_except_table11304
+ GCC_except_table11307
+ GCC_except_table11310
+ GCC_except_table11313
+ GCC_except_table11316
+ GCC_except_table11319
+ GCC_except_table11322
+ GCC_except_table11325
+ GCC_except_table11328
+ GCC_except_table11331
+ GCC_except_table11436
+ GCC_except_table11539
+ GCC_except_table11578
+ GCC_except_table11594
+ GCC_except_table11790
+ GCC_except_table11805
+ GCC_except_table11811
+ GCC_except_table11813
+ GCC_except_table11818
+ GCC_except_table11849
+ GCC_except_table11862
+ GCC_except_table11869
+ GCC_except_table11923
+ GCC_except_table11960
+ GCC_except_table11974
+ GCC_except_table11978
+ GCC_except_table11980
+ GCC_except_table12079
+ GCC_except_table12095
+ GCC_except_table12193
+ GCC_except_table1223
+ GCC_except_table12246
+ GCC_except_table12302
+ GCC_except_table12331
+ GCC_except_table12386
+ GCC_except_table12397
+ GCC_except_table12447
+ GCC_except_table12449
+ GCC_except_table12464
+ GCC_except_table12652
+ GCC_except_table12686
+ GCC_except_table12787
+ GCC_except_table12822
+ GCC_except_table12863
+ GCC_except_table12904
+ GCC_except_table12917
+ GCC_except_table12922
+ GCC_except_table12937
+ GCC_except_table12944
+ GCC_except_table12945
+ GCC_except_table12946
+ GCC_except_table12955
+ GCC_except_table12966
+ GCC_except_table1302
+ GCC_except_table13166
+ GCC_except_table13169
+ GCC_except_table13175
+ GCC_except_table13177
+ GCC_except_table13180
+ GCC_except_table13237
+ GCC_except_table13249
+ GCC_except_table13253
+ GCC_except_table13456
+ GCC_except_table13524
+ GCC_except_table13723
+ GCC_except_table13764
+ GCC_except_table13893
+ GCC_except_table1390
+ GCC_except_table1395
+ GCC_except_table13996
+ GCC_except_table14001
+ GCC_except_table14010
+ GCC_except_table14013
+ GCC_except_table14061
+ GCC_except_table14084
+ GCC_except_table14095
+ GCC_except_table14097
+ GCC_except_table14110
+ GCC_except_table14323
+ GCC_except_table14334
+ GCC_except_table14348
+ GCC_except_table14351
+ GCC_except_table14501
+ GCC_except_table14528
+ GCC_except_table14624
+ GCC_except_table1577
+ GCC_except_table1584
+ GCC_except_table1586
+ GCC_except_table1588
+ GCC_except_table1590
+ GCC_except_table1592
+ GCC_except_table1595
+ GCC_except_table1597
+ GCC_except_table1599
+ GCC_except_table1682
+ GCC_except_table1696
+ GCC_except_table1701
+ GCC_except_table1703
+ GCC_except_table1705
+ GCC_except_table1983
+ GCC_except_table2063
+ GCC_except_table2154
+ GCC_except_table2175
+ GCC_except_table2179
+ GCC_except_table2393
+ GCC_except_table2403
+ GCC_except_table2408
+ GCC_except_table2436
+ GCC_except_table2496
+ GCC_except_table2615
+ GCC_except_table2643
+ GCC_except_table2717
+ GCC_except_table2758
+ GCC_except_table2865
+ GCC_except_table2868
+ GCC_except_table2882
+ GCC_except_table2949
+ GCC_except_table2976
+ GCC_except_table2993
+ GCC_except_table2999
+ GCC_except_table3051
+ GCC_except_table3061
+ GCC_except_table3069
+ GCC_except_table3077
+ GCC_except_table3105
+ GCC_except_table3150
+ GCC_except_table3430
+ GCC_except_table3443
+ GCC_except_table3451
+ GCC_except_table3452
+ GCC_except_table3453
+ GCC_except_table3454
+ GCC_except_table3479
+ GCC_except_table3483
+ GCC_except_table3505
+ GCC_except_table3510
+ GCC_except_table3543
+ GCC_except_table3559
+ GCC_except_table3563
+ GCC_except_table3623
+ GCC_except_table3634
+ GCC_except_table3636
+ GCC_except_table3639
+ GCC_except_table3750
+ GCC_except_table3756
+ GCC_except_table3760
+ GCC_except_table3761
+ GCC_except_table3904
+ GCC_except_table4029
+ GCC_except_table4033
+ GCC_except_table4410
+ GCC_except_table4411
+ GCC_except_table4526
+ GCC_except_table4600
+ GCC_except_table4613
+ GCC_except_table4632
+ GCC_except_table4640
+ GCC_except_table4789
+ GCC_except_table4933
+ GCC_except_table4939
+ GCC_except_table4989
+ GCC_except_table5003
+ GCC_except_table5062
+ GCC_except_table5133
+ GCC_except_table5160
+ GCC_except_table5164
+ GCC_except_table5267
+ GCC_except_table5276
+ GCC_except_table5298
+ GCC_except_table5340
+ GCC_except_table5394
+ GCC_except_table5402
+ GCC_except_table5404
+ GCC_except_table5442
+ GCC_except_table5451
+ GCC_except_table5452
+ GCC_except_table5508
+ GCC_except_table5514
+ GCC_except_table5530
+ GCC_except_table5855
+ GCC_except_table5994
+ GCC_except_table6027
+ GCC_except_table6101
+ GCC_except_table6113
+ GCC_except_table6226
+ GCC_except_table6310
+ GCC_except_table6478
+ GCC_except_table6528
+ GCC_except_table6549
+ GCC_except_table680
+ GCC_except_table6917
+ GCC_except_table6930
+ GCC_except_table6939
+ GCC_except_table6956
+ GCC_except_table6957
+ GCC_except_table7023
+ GCC_except_table7024
+ GCC_except_table7029
+ GCC_except_table7030
+ GCC_except_table7033
+ GCC_except_table7039
+ GCC_except_table7044
+ GCC_except_table7049
+ GCC_except_table7050
+ GCC_except_table7099
+ GCC_except_table7104
+ GCC_except_table713
+ GCC_except_table716
+ GCC_except_table7162
+ GCC_except_table7178
+ GCC_except_table718
+ GCC_except_table720
+ GCC_except_table724
+ GCC_except_table7240
+ GCC_except_table7241
+ GCC_except_table7451
+ GCC_except_table7461
+ GCC_except_table7537
+ GCC_except_table7542
+ GCC_except_table7750
+ GCC_except_table7753
+ GCC_except_table7831
+ GCC_except_table7832
+ GCC_except_table7872
+ GCC_except_table7985
+ GCC_except_table8129
+ GCC_except_table8134
+ GCC_except_table8145
+ GCC_except_table8259
+ GCC_except_table8266
+ GCC_except_table8277
+ GCC_except_table8335
+ GCC_except_table8346
+ GCC_except_table8348
+ GCC_except_table8350
+ GCC_except_table8351
+ GCC_except_table8843
+ GCC_except_table886
+ GCC_except_table8880
+ GCC_except_table8946
+ GCC_except_table8988
+ GCC_except_table9049
+ GCC_except_table9259
+ GCC_except_table9269
+ GCC_except_table9271
+ GCC_except_table9273
+ GCC_except_table9275
+ GCC_except_table9279
+ GCC_except_table9281
+ GCC_except_table9293
+ GCC_except_table9310
+ GCC_except_table9323
+ GCC_except_table9329
+ GCC_except_table9336
+ GCC_except_table9384
+ GCC_except_table9390
+ GCC_except_table9396
+ GCC_except_table9528
+ GCC_except_table9587
+ GCC_except_table960
+ GCC_except_table9620
+ GCC_except_table9622
+ GCC_except_table9628
+ GCC_except_table9631
+ GCC_except_table9633
+ GCC_except_table9642
+ GCC_except_table9645
+ GCC_except_table9667
+ GCC_except_table9668
+ GCC_except_table9669
+ GCC_except_table9671
+ GCC_except_table9676
+ GCC_except_table969
+ GCC_except_table9785
+ GCC_except_table9955
+ GCC_except_table9961
+ GCC_except_table9980
+ _OBJC_CLASS_$_WFRemotelyCompletedAction
+ _OBJC_CLASS_$_WFVolumeFileLocation
+ _OBJC_CLASS_$_WFVolumePickerParameter
+ _OBJC_IVAR_$_WFBackgroundShortcutRunner._remotelyCompletedAction
+ _OBJC_IVAR_$_WFEnumerationParameter._joinsMultipleValuesWithDisjunction
+ _OBJC_IVAR_$_WFFilePickerParameter._editingWorkflowID
+ _OBJC_IVAR_$_WFFilePickerParameter._initialDirectoryURL
+ _OBJC_IVAR_$_WFRemoteExecutionRunRequest._acknowledgedAlert
+ _OBJC_IVAR_$_WFRemotelyCompletedAction._actionIndex
+ _OBJC_IVAR_$_WFRemotelyCompletedAction._alertButtonTitle
+ _OBJC_IVAR_$_WFRemotelyCompletedAction._alertMessage
+ _OBJC_IVAR_$_WFRemotelyCompletedAction._alertTitle
+ _OBJC_IVAR_$_WFRemotelyCompletedAction._output
+ _OBJC_IVAR_$_WFVolumeFileLocation._volumeName
+ _OBJC_IVAR_$_WFVolumeFileLocation._volumeUUID
+ _OBJC_IVAR_$_WFWorkflowControllerState._remotelyCompletedAction
+ _OBJC_METACLASS_$_WFRemotelyCompletedAction
+ _OBJC_METACLASS_$_WFVolumeFileLocation
+ _OBJC_METACLASS_$_WFVolumePickerParameter
+ _WFFileLocationTypeVolume
+ _WFParameterJoinsMultipleValuesWithDisjunctionKey
+ _WFRemoteExecuteActionIfApplicableReportingAcknowledgedAlert
+ __DATA_WFVolumePickerParameter
+ __METACLASS_DATA_WFVolumePickerParameter
+ __OBJC_$_CLASS_METHODS_WFActionDefinitionRegistry(WorkflowKit|WorkflowKit1|WorkflowKit2|WorkflowKit3|WorkflowKit4|WorkflowKit5|WorkflowKit6|WorkflowKit7|WorkflowKit8|WorkflowKit9|WorkflowKit10|WorkflowKit11|WorkflowKit12|WorkflowKit13|WorkflowKit14|WorkflowKit15|WorkflowKit16|WorkflowKit17|WorkflowKit18|WorkflowKit19|WorkflowKit20|WorkflowKit21|WorkflowKit22|WorkflowKit23|WorkflowKit24|WorkflowKit25|WorkflowKit26|WorkflowKit27|WorkflowKit28|WorkflowKit29|WorkflowKit30|WorkflowKit31|WorkflowKit32|WorkflowKit33|WorkflowKit34|WorkflowKit35|WorkflowKit36|WorkflowKit37|WorkflowKit38|WorkflowKit39|WorkflowKit40|WorkflowKit41|WorkflowKit42|WorkflowKit43|WorkflowKit44|WorkflowKit45|WorkflowKit46|WorkflowKit47|WorkflowKit48|WorkflowKit49|WorkflowKit50|WorkflowKit51|WorkflowKit52|WorkflowKit53|WorkflowKit54|WorkflowKit55|WorkflowKit56|WorkflowKit57|WorkflowKit58|WorkflowKit59|WorkflowKit60|WorkflowKit61|WorkflowKit62|WorkflowKit63|WorkflowKit64|WorkflowKit65|WorkflowKit66)
+ __OBJC_$_CLASS_METHODS_WFEnumerationParameter(WorkflowKit|WorkflowKit1|WFParameterPicker)
+ __OBJC_$_CLASS_METHODS_WFRemotelyCompletedAction
+ __OBJC_$_CLASS_METHODS_WFVolumeFileLocation
+ __OBJC_$_CLASS_PROP_LIST_WFRemotelyCompletedAction
+ __OBJC_$_INSTANCE_METHODS_WFEnumerationParameter(WorkflowKit|WorkflowKit1|WFParameterPicker)
+ __OBJC_$_INSTANCE_METHODS_WFRemotelyCompletedAction
+ __OBJC_$_INSTANCE_METHODS_WFVolumeFileLocation
+ __OBJC_$_INSTANCE_METHODS_WFVolumePickerParameter(WorkflowKit)
+ __OBJC_$_INSTANCE_VARIABLES_WFRemotelyCompletedAction
+ __OBJC_$_INSTANCE_VARIABLES_WFVolumeFileLocation
+ __OBJC_$_PROP_LIST_WFRemotelyCompletedAction
+ __OBJC_$_PROP_LIST_WFVariableDataSource
+ __OBJC_$_PROP_LIST_WFVolumeFileLocation
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_WFRemoteExecutionAlertHandling
+ __OBJC_$_PROTOCOL_METHOD_TYPES_WFRemoteExecutionAlertHandling
+ __OBJC_$_PROTOCOL_REFS_WFRemoteExecutionAlertHandling
+ __OBJC_CLASS_PROTOCOLS_$_WFEnumerationParameter(WorkflowKit|WorkflowKit1|WFParameterPicker)
+ __OBJC_CLASS_PROTOCOLS_$_WFRemotelyCompletedAction
+ __OBJC_CLASS_RO_$_WFRemotelyCompletedAction
+ __OBJC_CLASS_RO_$_WFVolumeFileLocation
+ __OBJC_LABEL_PROTOCOL_$_WFRemoteExecutionAlertHandling
+ __OBJC_METACLASS_RO_$_WFRemotelyCompletedAction
+ __OBJC_METACLASS_RO_$_WFVolumeFileLocation
+ __OBJC_PROTOCOL_$_WFRemoteExecutionAlertHandling
+ __OBJC_PROTOCOL_REFERENCE_$_WFRemoteExecutionAlertHandling
+ ___103+[WFWorkflowReference watchClockAppBundleIdentifierForAssociatedAppBundleIdentifier:actionIdentifiers:]_block_invoke
+ ___118-[WFBackgroundShortcutRunner workflowController:handleUnsupportedEnvironmentForAction:currentState:completionHandler:]_block_invoke
+ ___87-[WFBackgroundShortcutRunner presentAlertForRemotelyCompletedAction:completionHandler:]_block_invoke
+ ___WFRemoteExecuteActionIfApplicableReportingAcknowledgedAlert_block_invoke
+ ___block_descriptor_40_e8_32bs_e53_v32?0"WFContentCollection"8"WFAlert"16"NSError"24ls32l8
+ ___block_descriptor_40_e8_32s_e20_24?0"LNValue"8Q16ls32l8
+ ___block_descriptor_56_e8_32s40s48bs_e57_v24?0"WFRemoteExecutionRunRequestResponse"8"NSError"16ls32l8s48l8s40l8
+ ___block_descriptor_64_e8_32s40s48bs_e53_v32?0"WFContentCollection"8"WFAlert"16"NSError"24ls32l8s40l8s48l8
+ _flat unique So21WFWorkflowReferencing_p
+ _symbolic SDy_____SSG 10Foundation4UUIDV
+ _symbolic SDy_____SSG______pIgrzo_ 10Foundation4UUIDV s5ErrorP
+ _symbolic SS______pIgrzo_ s5ErrorP
+ _symbolic Say______pG So21WFWorkflowReferencingP
+ _symbolic So13WFInputActionCm
+ _symbolic So14WFOutputActionCm
+ _symbolic So15WFCommentActionCm
+ _symbolic So15WFNothingActionCm
+ _symbolic So18WFShowResultActionCm
+ _symbolic So19WFRunWorkflowActionCm
+ _symbolic So20WFFiniteRepeatActionCm
+ _symbolic So21WFForEachRepeatActionCm
+ _symbolic So21WFHomeAccessoryActionCm
+ _symbolic So22WFChooseFromMenuActionCm
+ _symbolic So24WFOpenUserActivityActionCm
+ _symbolic So25WFContentItemFilterActionCm
+ _symbolic So26WFHandleCustomIntentActionCm
+ _symbolic So27WFHandleDonatedIntentActionCm
+ _symbolic So29WFContentItemPropertiesActionCm
+ _symbolic So29WFGetHomeAccessoryStateActionCm
+ _symbolic _____ 11WorkflowKit23WFVolumePickerParameterC
+ _symbolic ______SSt 10Foundation4UUIDV
+ _symbolic ______p So21WFWorkflowReferencingP
+ _symbolic _____m 11WorkflowKit19WFConditionalActionC
+ _symbolic _____y_____SSG s17_NativeDictionaryV 10Foundation4UUIDV
+ _symbolic _____y_____SSG s18_DictionaryStorageC 10Foundation4UUIDV
+ _symbolic _____y______SStG s23_ContiguousArrayStorageC 10Foundation4UUIDV
- GCC_except_table10114
- GCC_except_table10149
- GCC_except_table10215
- GCC_except_table10222
- GCC_except_table10224
- GCC_except_table10226
- GCC_except_table10274
- GCC_except_table10279
- GCC_except_table10319
- GCC_except_table10322
- GCC_except_table10325
- GCC_except_table10328
- GCC_except_table10579
- GCC_except_table10601
- GCC_except_table10617
- GCC_except_table10663
- GCC_except_table10884
- GCC_except_table10911
- GCC_except_table10914
- GCC_except_table10930
- GCC_except_table10985
- GCC_except_table11129
- GCC_except_table11220
- GCC_except_table11226
- GCC_except_table11229
- GCC_except_table11232
- GCC_except_table11235
- GCC_except_table11238
- GCC_except_table11241
- GCC_except_table11244
- GCC_except_table11248
- GCC_except_table11257
- GCC_except_table11269
- GCC_except_table11272
- GCC_except_table11275
- GCC_except_table11278
- GCC_except_table11281
- GCC_except_table11287
- GCC_except_table11290
- GCC_except_table11293
- GCC_except_table11299
- GCC_except_table11404
- GCC_except_table11507
- GCC_except_table11546
- GCC_except_table11562
- GCC_except_table11758
- GCC_except_table11773
- GCC_except_table11779
- GCC_except_table11781
- GCC_except_table11786
- GCC_except_table11817
- GCC_except_table11830
- GCC_except_table11837
- GCC_except_table11891
- GCC_except_table11928
- GCC_except_table11942
- GCC_except_table11946
- GCC_except_table11948
- GCC_except_table12047
- GCC_except_table12063
- GCC_except_table12161
- GCC_except_table12214
- GCC_except_table1222
- GCC_except_table12270
- GCC_except_table12299
- GCC_except_table12354
- GCC_except_table12365
- GCC_except_table12415
- GCC_except_table12417
- GCC_except_table12432
- GCC_except_table12620
- GCC_except_table12654
- GCC_except_table12755
- GCC_except_table12790
- GCC_except_table12831
- GCC_except_table12872
- GCC_except_table12885
- GCC_except_table12890
- GCC_except_table12905
- GCC_except_table12912
- GCC_except_table12913
- GCC_except_table12914
- GCC_except_table12923
- GCC_except_table12934
- GCC_except_table1301
- GCC_except_table13087
- GCC_except_table13121
- GCC_except_table13124
- GCC_except_table13130
- GCC_except_table13135
- GCC_except_table13192
- GCC_except_table13204
- GCC_except_table13208
- GCC_except_table13411
- GCC_except_table13479
- GCC_except_table13678
- GCC_except_table13719
- GCC_except_table13848
- GCC_except_table1389
- GCC_except_table1394
- GCC_except_table13951
- GCC_except_table13956
- GCC_except_table13965
- GCC_except_table13968
- GCC_except_table14016
- GCC_except_table14039
- GCC_except_table14050
- GCC_except_table14052
- GCC_except_table14065
- GCC_except_table14258
- GCC_except_table14278
- GCC_except_table14289
- GCC_except_table14306
- GCC_except_table14456
- GCC_except_table14483
- GCC_except_table14579
- GCC_except_table1576
- GCC_except_table1583
- GCC_except_table1585
- GCC_except_table1587
- GCC_except_table1589
- GCC_except_table1591
- GCC_except_table1594
- GCC_except_table1596
- GCC_except_table1598
- GCC_except_table1681
- GCC_except_table1695
- GCC_except_table1700
- GCC_except_table1702
- GCC_except_table1704
- GCC_except_table1980
- GCC_except_table2056
- GCC_except_table2147
- GCC_except_table2168
- GCC_except_table2172
- GCC_except_table2386
- GCC_except_table2396
- GCC_except_table2401
- GCC_except_table2429
- GCC_except_table2489
- GCC_except_table2608
- GCC_except_table2636
- GCC_except_table2710
- GCC_except_table2751
- GCC_except_table2858
- GCC_except_table2861
- GCC_except_table2875
- GCC_except_table2942
- GCC_except_table2969
- GCC_except_table2986
- GCC_except_table2992
- GCC_except_table3044
- GCC_except_table3054
- GCC_except_table3062
- GCC_except_table3070
- GCC_except_table3098
- GCC_except_table3143
- GCC_except_table3423
- GCC_except_table3436
- GCC_except_table3437
- GCC_except_table3445
- GCC_except_table3446
- GCC_except_table3447
- GCC_except_table3472
- GCC_except_table3476
- GCC_except_table3498
- GCC_except_table3503
- GCC_except_table3536
- GCC_except_table3552
- GCC_except_table3556
- GCC_except_table3616
- GCC_except_table3627
- GCC_except_table3629
- GCC_except_table3632
- GCC_except_table3743
- GCC_except_table3747
- GCC_except_table3749
- GCC_except_table3753
- GCC_except_table3894
- GCC_except_table4017
- GCC_except_table4021
- GCC_except_table4399
- GCC_except_table4400
- GCC_except_table4514
- GCC_except_table4588
- GCC_except_table4601
- GCC_except_table4620
- GCC_except_table4628
- GCC_except_table4777
- GCC_except_table4915
- GCC_except_table4921
- GCC_except_table4977
- GCC_except_table4991
- GCC_except_table5050
- GCC_except_table5121
- GCC_except_table5148
- GCC_except_table5152
- GCC_except_table5255
- GCC_except_table5264
- GCC_except_table5286
- GCC_except_table5326
- GCC_except_table5380
- GCC_except_table5388
- GCC_except_table5390
- GCC_except_table5428
- GCC_except_table5437
- GCC_except_table5438
- GCC_except_table5494
- GCC_except_table5500
- GCC_except_table5516
- GCC_except_table5841
- GCC_except_table5980
- GCC_except_table6013
- GCC_except_table6087
- GCC_except_table6099
- GCC_except_table6212
- GCC_except_table6296
- GCC_except_table6464
- GCC_except_table6514
- GCC_except_table6535
- GCC_except_table679
- GCC_except_table6889
- GCC_except_table6902
- GCC_except_table6911
- GCC_except_table6928
- GCC_except_table6929
- GCC_except_table6991
- GCC_except_table6992
- GCC_except_table6997
- GCC_except_table6998
- GCC_except_table7001
- GCC_except_table7007
- GCC_except_table7012
- GCC_except_table7017
- GCC_except_table7018
- GCC_except_table7067
- GCC_except_table7072
- GCC_except_table712
- GCC_except_table7130
- GCC_except_table7146
- GCC_except_table715
- GCC_except_table717
- GCC_except_table719
- GCC_except_table7208
- GCC_except_table7209
- GCC_except_table723
- GCC_except_table7419
- GCC_except_table7429
- GCC_except_table7505
- GCC_except_table7510
- GCC_except_table7718
- GCC_except_table7721
- GCC_except_table7799
- GCC_except_table7800
- GCC_except_table7840
- GCC_except_table7953
- GCC_except_table8097
- GCC_except_table8102
- GCC_except_table8113
- GCC_except_table8227
- GCC_except_table8234
- GCC_except_table8245
- GCC_except_table8303
- GCC_except_table8314
- GCC_except_table8316
- GCC_except_table8318
- GCC_except_table8319
- GCC_except_table8811
- GCC_except_table8848
- GCC_except_table885
- GCC_except_table8914
- GCC_except_table8956
- GCC_except_table9017
- GCC_except_table9227
- GCC_except_table9233
- GCC_except_table9237
- GCC_except_table9239
- GCC_except_table9241
- GCC_except_table9243
- GCC_except_table9247
- GCC_except_table9249
- GCC_except_table9261
- GCC_except_table9278
- GCC_except_table9291
- GCC_except_table9304
- GCC_except_table9352
- GCC_except_table9358
- GCC_except_table9364
- GCC_except_table9496
- GCC_except_table9555
- GCC_except_table9588
- GCC_except_table959
- GCC_except_table9590
- GCC_except_table9596
- GCC_except_table9599
- GCC_except_table9601
- GCC_except_table9603
- GCC_except_table9610
- GCC_except_table9613
- GCC_except_table9636
- GCC_except_table9637
- GCC_except_table9639
- GCC_except_table9644
- GCC_except_table968
- GCC_except_table9753
- GCC_except_table9923
- GCC_except_table9929
- GCC_except_table9948
- _WFAppleIntelligenceActionIsHiddenForRegion
- __OBJC_$_CLASS_METHODS_WFActionDefinitionRegistry(WorkflowKit|WorkflowKit1|WorkflowKit2|WorkflowKit3|WorkflowKit4|WorkflowKit5|WorkflowKit6|WorkflowKit7|WorkflowKit8|WorkflowKit9|WorkflowKit10|WorkflowKit11|WorkflowKit12|WorkflowKit13|WorkflowKit14|WorkflowKit15|WorkflowKit16|WorkflowKit17|WorkflowKit18|WorkflowKit19|WorkflowKit20|WorkflowKit21|WorkflowKit22|WorkflowKit23|WorkflowKit24|WorkflowKit25|WorkflowKit26|WorkflowKit27|WorkflowKit28|WorkflowKit29|WorkflowKit30|WorkflowKit31|WorkflowKit32|WorkflowKit33|WorkflowKit34|WorkflowKit35|WorkflowKit36|WorkflowKit37|WorkflowKit38|WorkflowKit39|WorkflowKit40|WorkflowKit41|WorkflowKit42|WorkflowKit43|WorkflowKit44|WorkflowKit45|WorkflowKit46|WorkflowKit47|WorkflowKit48|WorkflowKit49|WorkflowKit50|WorkflowKit51|WorkflowKit52|WorkflowKit53|WorkflowKit54|WorkflowKit55|WorkflowKit56|WorkflowKit57|WorkflowKit58|WorkflowKit59|WorkflowKit60|WorkflowKit61|WorkflowKit62|WorkflowKit63|WorkflowKit64|WorkflowKit65|WorkflowKit66|WorkflowKit67|WorkflowKit68)
- __OBJC_$_INSTANCE_METHODS_WFEnumerationParameter(WorkflowKit|WFParameterPicker)
- __OBJC_CLASS_PROTOCOLS_$_WFEnumerationParameter(WorkflowKit|WFParameterPicker)
- ___block_descriptor_40_e8_32s_e40_"<WFParameterState>"24?0"LNValue"8Q16ls32l8
- ___block_descriptor_48_e8_32s40bs_e57_v24?0"WFRemoteExecutionRunRequestResponse"8"NSError"16ls32l8s40l8
- _symbolic Shy_____G 10Foundation4UUIDV
- _symbolic Shy_____GIegr_ 16GenerativeModels0aB12AvailabilityV0C0O15UnavailableInfoV0D6ReasonO
- _symbolic Shy_____G______pIgrzo_ 10Foundation4UUIDV s5ErrorP
- _symbolic _____ 16GenerativeModels0aB12AvailabilityV0C0O15UnavailableInfoV
- _symbolic _____y_____G s11_SetStorageC 10Foundation4UUIDV
CStrings:
+ "%s Acknowledging alert (%{public}@) without presenting it, the user interface will show it later"
+ "%s Failed to load possible states for parameter: %@ with error: %@"
+ "%s ToolKit client dropped a dialog request of type %{public}@ without implementing a ToolDialogHandler"
+ "%s Unable to present alert (%{public}@), cancelling it and failing the run request"
+ "%{public}@ already finished remotely, showing its result instead of running it again"
+ "%{public}@ finished remotely with an alert that can't be shown here, handing off"
+ "-[WFDialogTransformer handleUIRequestResponse:error:forRequest:shouldFailoverToLocalUI:completionHandler:]"
+ "<%@: %p, volumeUUID: %@, volumeName: %@, relativeSubpath: %@>"
+ "EnhancedSiri is disabled and the legacy partner is not offerable, not showing v2 entry for legacy partner"
+ "EnhancedSiri is disabled and the legacy partner is offerable, showing v2 entry for legacy partner"
+ "Failed to move a System Shortcut Entry to %{public}s: %@"
+ "Fetch System Shortcut bundle identifier"
+ "Fetch all System Shortcut bundle identifiers"
+ "Hiding Apple Intelligence section from drawer because Apple Intelligence actions are unavailable in this region"
+ "Hiding Use Model action because regional model access is disabled"
+ "Hiding legacy Montara partner from TopHits because it is not offerable"
+ "JoinsMultipleValuesWithDisjunction"
+ "Legacy partner not offerable because its availability is unknown"
+ "Legacy partner not offerable because the Montara use case is disabled"
+ "Legacy partner not offerable for reasons: %s"
+ "Move System Shortcut Entry"
+ "Moved a System Shortcut Entry from %{public}s to %{public}s when its widget first ran"
+ "Moving System Shortcut Entry %{public}s"
+ "Stopwatch"
+ "The shortcut couldn’t continue because a dialog couldn’t be presented."
+ "Timer"
+ "WFVolumeFileLocation.m"
+ "Web Knowledge will be unavailable because this device is regionally restricted"
+ "WorldClock"
+ "alertButtonTitle"
+ "alertMessage"
+ "alertTitle"
+ "com.apple.NanoAlarm"
+ "com.apple.NanoStopwatch"
+ "com.apple.NanoWorldClock"
+ "com.apple.clock"
+ "com.apple.clock."
+ "com.apple.mobiletimer-framework."
+ "com.apple.mobiletimer."
+ "com.apple.private.NanoTimer"
+ "remotelyCompletedAction"
+ "v32@?0@\"WFContentCollection\"8@\"WFAlert\"16@\"NSError\"24"
+ "volumeName"
+ "volumeUUID"
- "@\"<WFParameterState>\"24@?0@\"LNValue\"8Q16"
- "Apple Intelligence reported as disabled because the China additional policy applies"
- "CloudApp URL"
- "CloudApp URLs"
- "CloudApp URLs (Default Output Name)"
- "Content (WFInput)"
- "EnhancedSiri is disabled and Montara is unavailable, not showing v2 entry for legacy partner"
- "EnhancedSiri is disabled but Montara is available, showing v2 entry for legacy partner"
- "Fetch all System Shortcut tokens"
- "Hiding Montara from TopHits: Montara availability: %s"
- "Legacy Montara from TopHits marked unavailable for reasons: %s"
- "Link Privacy"
- "Link Privacy (WFCloudAppPrivacyType)"
- "Private (WFCloudAppPrivacyType)"
- "Public (WFCloudAppPrivacyType)"
- "Send via Messenger"
- "Send via Messenger (Action Name)"
- "Sends the input via Facebook Messenger"
- "Upload ${WFInput}"
- "Upload ${WFInput} (Parameter Summary)"
- "Upload to CloudApp"
- "Upload to CloudApp (Action Name)"
- "Uploads the input to CloudApp and returns the CloudApp URL."
- "WFChooseFromMenuAction"
- "WFCloudAppPrivacyType"
- "WFCloudAppUploadAction"
- "WFConditionalAction"
- "WFContentItemFilterAction"
- "WFContentItemPropertiesAction"
- "WFFBMessengerSendAction"
- "WFFiniteRepeatAction"
- "WFForEachRepeatAction"
- "WFGetHomeAccessoryStateAction"
- "WFHandleCustomIntentAction"
- "WFHandleDonatedIntentAction"
- "WFHomeAccessoryAction"
- "WFOpenUserActivityAction"
- "WFRunWorkflowAction"
- "WFShowResultAction"
- "WFUnavailableResource"
- "Web Knowledge will be unavailable because this is a Chinese-region device"
- "com.compuserve.gif"
- "com.facebook.Messenger"
- "is.workflow.actions.cloudapp.upload"
- "is.workflow.actions.cloudapp.upload - Parameter Enumeration Item for action, parameter: Link Privacy"
- "is.workflow.actions.cloudapp.upload - Parameter label for action"
- "is.workflow.actions.cloudapp.upload - Parameter placeholder for action, parameter Content"
- "is.workflow.actions.facebook.messenger.send"
- "messenger|facebook|fb|send|text|gif|image|video"
```
