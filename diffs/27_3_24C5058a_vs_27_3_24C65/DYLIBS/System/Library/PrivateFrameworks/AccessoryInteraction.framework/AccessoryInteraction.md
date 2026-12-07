## AccessoryInteraction

> `/System/Library/PrivateFrameworks/AccessoryInteraction.framework/AccessoryInteraction`

```diff

 39.0.1.0.1
-  __TEXT.__text: 0x952ec
-  __TEXT.__objc_methlist: 0x72d0
-  __TEXT.__const: 0xd60
-  __TEXT.__oslogstring: 0x2a926
-  __TEXT.__cstring: 0x7437
+  __TEXT.__text: 0xa5f00
+  __TEXT.__objc_methlist: 0x7408
+  __TEXT.__const: 0x1990
+  __TEXT.__oslogstring: 0x2ab96
+  __TEXT.__cstring: 0x7767
   __TEXT.__gcc_except_tab: 0x104
-  __TEXT.__swift5_typeref: 0x67c
-  __TEXT.__swift5_reflstr: 0x3a5
-  __TEXT.__swift5_assocty: 0x18
-  __TEXT.__swift5_fieldmd: 0x458
-  __TEXT.__constg_swiftt: 0x808
-  __TEXT.__swift5_capture: 0x150
-  __TEXT.__swift5_protos: 0x10
-  __TEXT.__swift5_proto: 0x1c
-  __TEXT.__swift5_types: 0x58
-  __TEXT.__unwind_info: 0x1750
-  __TEXT.__eh_frame: 0x190
+  __TEXT.__swift5_typeref: 0xc8e
+  __TEXT.__swift5_reflstr: 0x865
+  __TEXT.__swift5_assocty: 0x90
+  __TEXT.__swift5_fieldmd: 0x8fc
+  __TEXT.__constg_swiftt: 0xd04
+  __TEXT.__swift5_capture: 0x4a4
+  __TEXT.__swift5_builtin: 0x3c
+  __TEXT.__swift5_protos: 0x28
+  __TEXT.__swift5_proto: 0x88
+  __TEXT.__swift5_types: 0x9c
+  __TEXT.__swift5_mpenum: 0x2c
+  __TEXT.__unwind_info: 0x1a58
+  __TEXT.__eh_frame: 0x3b0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x1230
-  __DATA_CONST.__objc_classlist: 0x240
+  __DATA_CONST.__const: 0x1258
+  __DATA_CONST.__objc_classlist: 0x268
   __DATA_CONST.__objc_catlist: 0x28
-  __DATA_CONST.__objc_protolist: 0xe8
+  __DATA_CONST.__objc_protolist: 0x118
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4500
-  __DATA_CONST.__objc_protorefs: 0x40
+  __DATA_CONST.__objc_selrefs: 0x4540
+  __DATA_CONST.__objc_protorefs: 0x60
   __DATA_CONST.__objc_superrefs: 0x168
   __DATA_CONST.__objc_arraydata: 0x58
-  __DATA_CONST.__got: 0x7a0
-  __AUTH_CONST.__const: 0xe80
-  __AUTH_CONST.__cfstring: 0x7d40
-  __AUTH_CONST.__objc_const: 0xc5f8
+  __DATA_CONST.__got: 0x7e8
+  __AUTH_CONST.__const: 0x1a18
+  __AUTH_CONST.__cfstring: 0x7dc0
+  __AUTH_CONST.__objc_const: 0xe040
   __AUTH_CONST.__objc_intobj: 0x390
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__objc_arrayobj: 0x30
-  __AUTH_CONST.__auth_got: 0xb88
-  __AUTH.__objc_data: 0x9f0
-  __AUTH.__data: 0x288
-  __DATA.__objc_ivar: 0x700
-  __DATA.__data: 0xb30
-  __DATA.__bss: 0x380
+  __AUTH_CONST.__auth_got: 0xcf8
+  __AUTH.__objc_data: 0xb58
+  __AUTH.__data: 0x648
+  __DATA.__objc_ivar: 0x708
+  __DATA.__data: 0xf10
+  __DATA.__bss: 0xd80
+  __DATA.__common: 0x30
   __DATA_DIRTY.__objc_data: 0x1478
-  __DATA_DIRTY.__data: 0x2e8
+  __DATA_DIRTY.__data: 0x2f8
   __DATA_DIRTY.__bss: 0x90
   - /System/Library/Frameworks/Combine.framework/Combine
   - /System/Library/Frameworks/CoreBluetooth.framework/CoreBluetooth

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 2782
-  Symbols:   3810
-  CStrings:  2704
+  Functions: 3132
+  Symbols:   3987
+  CStrings:  2745
 
Symbols:
+ -[ANMetricManager submitHardwareFaultsMetrics:serialNumber:isSharedWithUser:isMeDevice:firmwareVersion:productId:vendorId:isState1:]
+ -[ANMetricManager submitState1AdvertisementMetricsWithSerialNumber:isSharedWithUser:isMeDevice:firmwareVersion:productId:vendorId:]
+ -[ANMetricManager submitState2MetricsWithFaults:serialNumber:isSharedWithUser:isMeDevice:firmwareVersion:productId:vendorId:]
+ -[ANService registerState2TagNotificationsForClient:]
+ GCC_except_table118
+ _OBJC_CLASS_$__TtC20AccessoryInteraction19ANState1Coordinator
+ _OBJC_IVAR_$_ANService._state1Coordinator
+ _OBJC_IVAR_$_ANService._state2TagNotificationClients
+ _OBJC_METACLASS_$__TtC20AccessoryInteraction19ANState1Coordinator
+ __DATA__TtC20AccessoryInteraction16ANState1Sequence
+ __DATA__TtC20AccessoryInteraction19ANState1Coordinator
+ __DATA__TtC20AccessoryInteraction20ANState1MetricLogger
+ __DATA__TtC20AccessoryInteraction24ANState1TransportManager
+ __DATA__TtC20AccessoryInteraction27ANState1PeripheralRetriever
+ __INSTANCE_METHODS__TtC20AccessoryInteraction19ANState1Coordinator
+ __INSTANCE_METHODS__TtC20AccessoryInteraction24ANState1TransportManager
+ __IVARS__TtC20AccessoryInteraction16ANState1Sequence
+ __IVARS__TtC20AccessoryInteraction17ANState1Transport
+ __IVARS__TtC20AccessoryInteraction19ANState1Coordinator
+ __IVARS__TtC20AccessoryInteraction20ANState1MetricLogger
+ __IVARS__TtC20AccessoryInteraction24ANState1TransportManager
+ __IVARS__TtC20AccessoryInteraction27ANState1PeripheralRetriever
+ __METACLASS_DATA__TtC20AccessoryInteraction16ANState1Sequence
+ __METACLASS_DATA__TtC20AccessoryInteraction19ANState1Coordinator
+ __METACLASS_DATA__TtC20AccessoryInteraction20ANState1MetricLogger
+ __METACLASS_DATA__TtC20AccessoryInteraction24ANState1TransportManager
+ __METACLASS_DATA__TtC20AccessoryInteraction27ANState1PeripheralRetriever
+ __OBJC_$_PROP_LIST_ANReconciledInformationProtocol
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_ANKeyReconcilerProtocol
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_ANReconciledInformationProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_ANKeyReconcilerProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_ANReconciledInformationProtocol
+ __OBJC_$_PROTOCOL_REFS_ANKeyReconcilerProtocol
+ __OBJC_$_PROTOCOL_REFS_ANReconciledInformationProtocol
+ __OBJC_LABEL_PROTOCOL_$_ANKeyReconcilerProtocol
+ __OBJC_LABEL_PROTOCOL_$_ANReconciledInformationProtocol
+ __OBJC_PROTOCOL_$_ANKeyReconcilerProtocol
+ __OBJC_PROTOCOL_$_ANReconciledInformationProtocol
+ __PROTOCOLS__TtC20AccessoryInteraction24ANState1TransportManager
+ ___51-[ANService onAdvertisement:reconciledInformation:]_block_invoke
+ ___block_descriptor_40_e8_32o_e19_v20?0"NSUUID"8I16ls32l8
+ ___swift_allocate_boxed_opaque_existential_0
+ ___swift_allocate_boxed_opaque_existential_1
+ ___swift_closure_destructor.2Tm
+ ___swift_closure_destructor.30Tm
+ ___swift_closure_destructor.9Tm
+ ___swift_destroy_boxed_opaque_existential_0Tm
+ ___swift_exist.box.addr_destructor
+ ___swift_memcpy32_8
+ ___swift_memcpy57_8
+ ___swift_memcpy8_8
+ ___swift_memcpy9_8
+ _associated conformance 20AccessoryInteraction16ANState1SequenceC0D5Error33_D939B1BCA522291BD7D71416D2C5689CLLOSHAASQ
+ _associated conformance 20AccessoryInteraction27ANState1PeripheralRetrieverCAA012ANPeripheralE0AA0D0AaDP_AA0F8Protocol
+ _associated conformance 20AccessoryInteraction9CLLogItemV10VisibilityOSHAASQ
+ _associated conformance So16ANHardwareFaultsVs10SetAlgebraSCSQ
+ _associated conformance So16ANHardwareFaultsVs10SetAlgebraSCs25ExpressibleByArrayLiteral
+ _associated conformance So16ANHardwareFaultsVs9OptionSetSCSY
+ _associated conformance So16ANHardwareFaultsVs9OptionSetSCs0D7Algebra
+ _flat unique So20SPConnectionMaterial_p
+ _flat unique So22ANSimpleBeaconProvider_p
+ _flat unique So23ANKeyReconcilerProtocol_p
+ _flat unique So31ANReconciledInformationProtocol_p
+ _get_enum_tag_for_layout_string 20AccessoryInteraction16ANState1SequenceC5State33_D939B1BCA522291BD7D71416D2C5689CLLO
+ _get_enum_tag_for_layout_string ypSg
+ _memcmp
+ _objc_release_x1
+ _swift_allocBox
+ _swift_allocError
+ _swift_bridgeObjectRelease_n
+ _swift_bridgeObjectRetain_n
+ _swift_cvw_allocateGenericValueMetadataWithLayoutString
+ _swift_getAssociatedConformanceWitness
+ _swift_getAssociatedTypeWitness
+ _swift_getForeignTypeMetadata
+ _swift_release_n
+ _swift_release_x9
+ _swift_retain_x1
+ _swift_retain_x10
+ _swift_retain_x24
+ _swift_retain_x25
+ _swift_retain_x26
+ _swift_retain_x8
+ _swift_unknownObjectRetain_n
+ _swift_weakDestroy
+ _swift_weakInit
+ _swift_weakLoadStrong
+ _swift_willThrow
+ _swift_willThrowTypedImpl
+ _symbolic $s20AccessoryInteraction21ANCompanionLinkOpenerP
+ _symbolic $s20AccessoryInteraction24ANState1SequenceProtocolP
+ _symbolic $s20AccessoryInteraction24ANState1TransportFactoryP
+ _symbolic $s20AccessoryInteraction25ANState1TransportProtocolP
+ _symbolic $s20AccessoryInteraction26ANState1PeripheralRegistryP
+ _symbolic $s20AccessoryInteraction28ANState1MetricLoggerProtocolP
+ _symbolic $sSY
+ _symbolic $ss10SetAlgebraP
+ _symbolic $ss25ExpressibleByArrayLiteralP
+ _symbolic $ss9OptionSetP
+ _symbolic 10Peripheral_____Qy_ 20AccessoryInteraction21ANPeripheralRetrieverP
+ _symbolic 10Peripheral_____QzSg 20AccessoryInteraction24ANCentralManagerProtocolP
+ _symbolic B0
+ _symbolic B1
+ _symbolic Ieg_
+ _symbolic SB_p
+ _symbolic SDy_____So8SPBeaconCG 10Foundation4UUIDV
+ _symbolic SDy___________pG 10Foundation4UUIDV 20AccessoryInteraction24ANState1SequenceProtocolP
+ _symbolic SDy___________pG 10Foundation4UUIDV 20AccessoryInteraction25ANState1TransportProtocolP
+ _symbolic Say______pG So20SPConnectionMaterialP
+ _symbolic Si
+ _symbolic Si6actual_t
+ _symbolic So14SPSimpleBeaconC
+ _symbolic So6NSUUIDC_____IeyByy_ So16ANHardwareFaultsV
+ _symbolic So8SPBeaconC
+ _symbolic So8SPBeaconCSo14SPSimpleBeaconCIeggg_
+ _symbolic Ss
+ _symbolic Sz_p
+ _symbolic _____ 10Foundation4UUIDV
+ _symbolic _____ 20AccessoryInteraction15ANCompanionLinkO14InboundMessageO
+ _symbolic _____ 20AccessoryInteraction15ANCompanionLinkO14InboundMessageO13DecodingErrorO
+ _symbolic _____ 20AccessoryInteraction15ANCompanionLinkO14TransportErrorO
+ _symbolic _____ 20AccessoryInteraction15ANCompanionLinkO4NackV
+ _symbolic _____ 20AccessoryInteraction15ANCompanionLinkO7SessionC17RegistrationErrorO
+ _symbolic _____ 20AccessoryInteraction16ANState1SequenceC
+ _symbolic _____ 20AccessoryInteraction16ANState1SequenceC0D5Error33_D939B1BCA522291BD7D71416D2C5689CLLO
+ _symbolic _____ 20AccessoryInteraction16ANState1SequenceC5State33_D939B1BCA522291BD7D71416D2C5689CLLO
+ _symbolic _____ 20AccessoryInteraction17ANState1TransportC
+ _symbolic _____ 20AccessoryInteraction17ANState1TransportC12ConnectError33_8D2EDEAD294BED8C5CA3BFC6CAE61537LLO
+ _symbolic _____ 20AccessoryInteraction19ANState1CoordinatorC
+ _symbolic _____ 20AccessoryInteraction20ANState1MetricLoggerC
+ _symbolic _____ 20AccessoryInteraction24ANState1TransportManagerC
+ _symbolic _____ 20AccessoryInteraction25ANState1AdvertisementDataV
+ _symbolic _____ 20AccessoryInteraction27ANState1PeripheralRetrieverC
+ _symbolic _____ 20AccessoryInteraction9CLLogItemV
+ _symbolic _____ 20AccessoryInteraction9CLLogItemV10VisibilityO
+ _symbolic _____ So16ANHardwareFaultsV
+ _symbolic _____ s12StaticStringV
+ _symbolic _____ s6UInt32V
+ _symbolic _____6opcode_AA12commandErrort s5UInt8V
+ _symbolic _____6opcode______7payloadt s5UInt8V 10Foundation4DataV
+ _symbolic _____6opcode_t s5UInt8V
+ _symbolic _____Sg 20AccessoryInteraction15ANCompanionLinkO7SessionC
+ _symbolic _____Sg 20AccessoryInteraction25ANState1AdvertisementDataV
+ _symbolic _____SgXw 20AccessoryInteraction16ANState1SequenceC
+ _symbolic _____SgXw 20AccessoryInteraction19ANState1CoordinatorC
+ _symbolic _____SgXw 20AccessoryInteraction20ANState1MetricLoggerC
+ _symbolic _____SgXwz_Xx 20AccessoryInteraction16ANState1SequenceC
+ _symbolic _____SgXwz_Xx 20AccessoryInteraction19ANState1CoordinatorC
+ _symbolic _____SgXwz_Xx 20AccessoryInteraction20ANState1MetricLoggerC
+ _symbolic __________Iegny_ 10Foundation4UUIDV So16ANHardwareFaultsV
+ _symbolic ______p 20AccessoryInteraction15ANCompanionLinkO9TransportP
+ _symbolic ______p 20AccessoryInteraction24ANState1TransportFactoryP
+ _symbolic ______p 20AccessoryInteraction28ANState1MetricLoggerProtocolP
+ _symbolic ______p So20SPConnectionMaterialP
+ _symbolic ______p So22ANSimpleBeaconProviderP
+ _symbolic ______p So23ANKeyReconcilerProtocolP
+ _symbolic ______p So31ANReconciledInformationProtocolP
+ _symbolic ______p s5ErrorP
+ _symbolic ______pSgXw 20AccessoryInteraction26ANState1PeripheralRegistryP
+ _symbolic ______p_____c 20AccessoryInteraction24ANState1SequenceProtocolP AA0C17AdvertisementDataV
+ _symbolic ______p_____c 20AccessoryInteraction25ANState1TransportProtocolP AA0C17AdvertisementDataV
+ _symbolic ______p_y_____y___________pGct 20AccessoryInteraction21ANCompanionLinkOpenerP s6ResultOsRi_zRi0_zrlE So16ANHardwareFaultsV s5ErrorP
+ _symbolic _____y_____G 20AccessoryInteraction10ANThrottleC 10Foundation4UUIDV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 20AccessoryInteraction9CLLogItemV
+ _symbolic _____y_____SdG s18_DictionaryStorageC 10Foundation4UUIDV
+ _symbolic _____y_____So8SPBeaconCG s18_DictionaryStorageC 10Foundation4UUIDV
+ _symbolic _____y__________G 20AccessoryInteraction17ANState1TransportC AA16ANCentralManagerC AA0C19PeripheralRetrieverC
+ _symbolic _____y__________G s18_DictionaryStorageC s5UInt8V 20AccessoryInteraction15ANCompanionLinkO7RequestC
+ _symbolic _____y___________pG s18_DictionaryStorageC 10Foundation4UUIDV 20AccessoryInteraction24ANState1SequenceProtocolP
+ _symbolic _____y___________pG s18_DictionaryStorageC 10Foundation4UUIDV 20AccessoryInteraction25ANState1TransportProtocolP
+ _symbolic _____y___________pGIegg_ s6ResultOsRi_zRi0_zrlE So16ANHardwareFaultsV s5ErrorP
+ _symbolic _____yxq_GSgXw 20AccessoryInteraction17ANState1TransportC
+ _symbolic _____yxq_GSgXwz_x_q______Rz_____R_10Peripheral_____Qy_AF_____Rtzr0_lXX 20AccessoryInteraction17ANState1TransportC AA24ANCentralManagerProtocolP AA21ANPeripheralRetrieverP AG AE
+ _symbolic _____yyXlG s23_ContiguousArrayStorageC
+ _symbolic q_
+ _symbolic ypSg
+ _type_layout_string 20AccessoryInteraction15ANCompanionLinkO4NackV
+ _type_layout_string 20AccessoryInteraction16ANState1SequenceC5State33_D939B1BCA522291BD7D71416D2C5689CLLO
+ _type_layout_string 20AccessoryInteraction9CLLogItemV
+ _type_layout_string So16ANHardwareFaultsV
- -[ANMetricManager submitHardwareFaultsMetrics:serialNumber:isSharedWithUser:isMeDevice:firmwareVersion:productId:vendorId:]
- GCC_except_table117
- ___90-[ANService beginServiceWithScannerClient:zoneMonitor:commuteMetricManager:keyReconciler:]_block_invoke_2
CStrings:
+ "#durian #state1 adv match"
+ "#durian #state1 canSendDataTo"
+ "#durian #state1 cancelPeripheralConnection"
+ "#durian #state1 connect"
+ "#durian #state1 connect failed"
+ "#durian #state1 didConnect"
+ "#durian #state1 didDisconnect"
+ "#durian #state1 didFailToConnect"
+ "#durian #state1 didReceive"
+ "#durian #state1 didReceive ack"
+ "#durian #state1 didReceive decode failed"
+ "#durian #state1 didReceive nack"
+ "#durian #state1 didReceive response"
+ "#durian #state1 didSend"
+ "#durian #state1 reporting state2"
+ "#durian #state1 willSend"
+ "AccessoryInteraction.ANState1Coordinator"
+ "advertisementCount"
+ "bytes"
+ "com.apple.proximity.state1advertisement"
+ "com.apple.proximity.state2"
+ "data"
+ "index"
+ "isState1"
+ "item"
+ "ltk"
+ "opcode"
+ "payload"
+ "periph"
+ "v20@?0@\"NSUUID\"8I16"
+ "{\"msg\":\"%{public}s\"%{private}s%{sensitive}s}"
+ "{\"msg\":\"%{public}s\"%{private}s}"
+ "{\"msg\":\"%{public}s\"%{public}s%{private}s%{sensitive}s}"
+ "{\"msg\":\"%{public}s\"%{public}s%{private}s}"
+ "{\"msg\":\"%{public}s\"%{public}s%{sensitive}s}"
+ "{\"msg\":\"%{public}s\"%{public}s}"
+ "{\"msg\":\"%{public}s\"%{sensitive}s}"
+ "{\"msg\":\"%{public}s\"}"
+ "{\"msg%{public}.0s\":\"#durian #metrics send state1 advertisement event\", \"event\":%{private, location:escape_only}@}"
+ "{\"msg%{public}.0s\":\"#durian #metrics send state2 event\", \"event\":%{private, location:escape_only}@}"
+ "{\"msg%{public}.0s\":\"#durian #state1 status\", \"active\":%{public}hhd}"
```
