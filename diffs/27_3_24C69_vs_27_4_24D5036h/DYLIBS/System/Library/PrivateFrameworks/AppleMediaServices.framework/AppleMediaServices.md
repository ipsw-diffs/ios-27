## AppleMediaServices

> `/System/Library/PrivateFrameworks/AppleMediaServices.framework/AppleMediaServices`

```diff

-10.2.18.0.0
-  __TEXT.__text: 0x8f493c
+10.3.3.2.1
+  __TEXT.__text: 0x902c64
   __TEXT.__delay_helper: 0x114
-  __TEXT.__lazy_helpers: 0x42f4
-  __TEXT.__objc_methlist: 0x26a7c
-  __TEXT.__const: 0x61db8
+  __TEXT.__lazy_helpers: 0x4860
+  __TEXT.__objc_methlist: 0x26bd4
+  __TEXT.__const: 0x635f8
   __TEXT.__dlopen_cstrs: 0xa54
-  __TEXT.__cstring: 0x32a88
-  __TEXT.__swift5_typeref: 0x98a3
-  __TEXT.__swift5_reflstr: 0x735e
-  __TEXT.__swift5_assocty: 0x14d0
-  __TEXT.__constg_swiftt: 0x8170
-  __TEXT.__swift5_builtin: 0x58c
-  __TEXT.__swift5_fieldmd: 0x8670
-  __TEXT.__swift5_proto: 0x18e0
-  __TEXT.__swift5_types: 0x99c
-  __TEXT.__swift_as_entry: 0xb40
-  __TEXT.__swift_as_ret: 0xe1c
-  __TEXT.__swift_as_cont: 0x1bac
-  __TEXT.__swift5_capture: 0x7e3c
-  __TEXT.__swift5_mpenum: 0xf0
+  __TEXT.__cstring: 0x32f3a
+  __TEXT.__swift5_typeref: 0x9ba3
+  __TEXT.__swift5_reflstr: 0x74ee
+  __TEXT.__swift5_assocty: 0x1530
+  __TEXT.__constg_swiftt: 0x843c
+  __TEXT.__swift5_builtin: 0x5c8
+  __TEXT.__swift5_fieldmd: 0x8a9c
+  __TEXT.__swift5_proto: 0x19d0
+  __TEXT.__swift5_types: 0x9f8
+  __TEXT.__swift_as_entry: 0xb6c
+  __TEXT.__swift_as_ret: 0xe54
+  __TEXT.__swift_as_cont: 0x1c0c
+  __TEXT.__swift5_capture: 0x7ec8
+  __TEXT.__swift5_mpenum: 0x100
   __TEXT.__swift5_protos: 0x164
-  __TEXT.__oslogstring: 0x395ba
+  __TEXT.__oslogstring: 0x39651
   __TEXT.__gcc_except_tab: 0x5650
   __TEXT.__ustring: 0x204
-  __TEXT.__unwind_info: 0x17c08
-  __TEXT.__eh_frame: 0x210c4
+  __TEXT.__unwind_info: 0x18478
+  __TEXT.__eh_frame: 0x21a8c
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0xf0
   __DATA_CONST.__objc_protolist: 0x520
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x11078
+  __DATA_CONST.__objc_selrefs: 0x11118
   __DATA_CONST.__objc_protorefs: 0x290
   __DATA_CONST.__objc_superrefs: 0xd40
   __DATA_CONST.__objc_arraydata: 0x5f8
-  __DATA_CONST.__got: 0x1c38
-  __AUTH_CONST.__const: 0x3f3e0
-  __AUTH_CONST.__cfstring: 0x24fe0
-  __AUTH_CONST.__objc_const: 0x43dd8
-  __AUTH_CONST.__lazy_load_got: 0x638
+  __DATA_CONST.__got: 0x1c60
+  __AUTH_CONST.__const: 0x40130
+  __AUTH_CONST.__cfstring: 0x25100
+  __AUTH_CONST.__objc_const: 0x44028
+  __AUTH_CONST.__lazy_load_got: 0x6b8
   __AUTH_CONST.__objc_intobj: 0xd38
   __AUTH_CONST.__objc_arrayobj: 0x180
   __AUTH_CONST.__objc_dictobj: 0x118
-  __AUTH_CONST.__auth_got: 0x28e0
-  __AUTH.__objc_data: 0xbc50
-  __AUTH.__data: 0x3900
-  __DATA.__objc_ivar: 0x1b54
-  __DATA.__data: 0x97ec
-  __DATA.__bss: 0x29090
-  __DATA.__common: 0xb74
-  __DATA_DIRTY.__objc_ivar: 0x75c
+  __AUTH_CONST.__auth_got: 0x29c0
+  __AUTH.__objc_data: 0xbc40
+  __AUTH.__data: 0x38c8
+  __DATA.__objc_ivar: 0x1b60
+  __DATA.__data: 0x9b50
+  __DATA.__bss: 0x2ae90
+  __DATA.__common: 0xb7c
+  __DATA_DIRTY.__objc_ivar: 0x764
   __DATA_DIRTY.__objc_data: 0x5d68
-  __DATA_DIRTY.__data: 0x2e30
-  __DATA_DIRTY.__bss: 0x6330
-  __DATA_DIRTY.__common: 0xa0
+  __DATA_DIRTY.__data: 0x2de8
+  __DATA_DIRTY.__bss: 0x6350
+  __DATA_DIRTY.__common: 0x98
   - /System/Library/Frameworks/Accounts.framework/Accounts
   - /System/Library/Frameworks/CFNetwork.framework/CFNetwork
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
   - /usr/lib/swift/libswiftCoreImage.dylib
+  - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftCoreMIDI.dylib
   - /usr/lib/swift/libswiftDarwin.dylib
   - /usr/lib/swift/libswiftDispatch.dylib

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 37411
-  Symbols:   28094
-  CStrings:  10111
+  Functions: 37857
+  Symbols:   28248
+  CStrings:  10148
 
Symbols:
+ +[AMSDefaults setUseDocumentUploadDevelopmentEnvironment:]
+ +[AMSDefaults useDocumentUploadDevelopmentEnvironment]
+ +[AMSFinanceActionResponse _handleGotoURL:taskInfo:gotoType:accountURL:tidContinue:retryOnSuccess:failOnDismiss:]
+ +[AMSFinanceActionResponse _presentEngagementForURL:taskInfo:signatureResumption:failOnDismiss:]
+ +[AMSFinanceDialogResponse responseDictionaryContainsPaymentSheetInfo:]
+ +[AMSSubscriptionInviteTask bagSubProfileVersion]
+ +[AMSSubscriptionInviteTask bagSubProfile]
+ +[AMSSubscriptionInviteTask createBagForSubProfile]
+ -[AMSFinanceActionResponse detached]
+ -[AMSFinanceActionResponse setDetached:]
+ -[AMSMetricsLoadURLContext paymentSheetResponse]
+ -[AMSMetricsLoadURLEvent paymentSheetResponse]
+ -[AMSMetricsLoadURLEvent setPaymentSheetResponse:]
+ -[AMSSubscriptionInviteTask AMSURLSession:task:handleAuthenticateRequest:completion:]
+ -[AMSSubscriptionInviteTask AMSURLSession:task:handleDialogRequest:completion:]
+ -[AMSSubscriptionInviteTask _fetchSubscriptionInfo]
+ -[AMSSubscriptionInviteTask _presentInterruptionWithOriginalTransactionId:subscriptionInfo:]
+ -[AMSSubscriptionInviteTask _presentWithOriginalTransactionId:subscriptionInfo:]
+ -[AMSSubscriptionInviteTask _presentationUnavailableError]
+ -[AMSSubscriptionInviteTask presentationDelegate]
+ -[AMSSubscriptionInviteTask session]
+ -[AMSSubscriptionInviteTask setPresentationDelegate:]
+ -[AMSSubscriptionInviteTask setSession:]
+ -[AMSURLTaskInfo paymentSheetResponse]
+ -[AMSURLTaskInfo setPaymentSheetResponse:]
+ _CKErrorDomain
+ _CKErrorDomain$lazyGOT
+ _CKErrorDomain$lazyGOT$loadHelper_x8$for$_$sSC11CKErrorCodeLeV11errorDomainSSvgZ+0
+ _OBJC_CLASS_$_CKAsset
+ _OBJC_CLASS_$_CKAsset$lazyGOT
+ _OBJC_CLASS_$_CKAsset$lazyGOT$loadHelper_x8
+ _OBJC_CLASS_$_CKContainer
+ _OBJC_CLASS_$_CKContainer$lazyGOT
+ _OBJC_CLASS_$_CKContainer$lazyGOT$loadHelper_x8
+ _OBJC_CLASS_$_CKContainerID
+ _OBJC_CLASS_$_CKContainerID$lazyGOT
+ _OBJC_CLASS_$_CKContainerID$lazyGOT$loadHelper_x2
+ _OBJC_CLASS_$_CKOperationConfiguration
+ _OBJC_CLASS_$_CKOperationConfiguration$lazyGOT
+ _OBJC_CLASS_$_CKOperationConfiguration$lazyGOT$loadHelper_x8
+ _OBJC_CLASS_$_CKRecord
+ _OBJC_CLASS_$_CKRecord$lazyGOT
+ _OBJC_CLASS_$_CKRecord$lazyGOT$loadHelper_x2
+ _OBJC_CLASS_$_CKRecordID
+ _OBJC_CLASS_$_CKRecordID$lazyGOT
+ _OBJC_CLASS_$_CKRecordID$lazyGOT$loadHelper_x2$for$_OUTLINED_FUNCTION_6+8
+ _OBJC_CLASS_$_CKRecordID$lazyGOT$loadHelper_x8
+ _OBJC_CLASS_$_DIDocUploadSession$lazyGOT$loadHelper_x8$for$_OUTLINED_FUNCTION_92+8
+ _OBJC_CLASS_$_DIUploadAsset$lazyGOT$loadHelper_x2$for$_OUTLINED_FUNCTION_65+12
+ _OBJC_IVAR_$_AMSFinanceActionResponse._detached
+ _OBJC_IVAR_$_AMSMetricsLoadURLContext._paymentSheetResponse
+ _OBJC_IVAR_$_AMSURLTaskInfo._paymentSheetResponse
+ __OBJC_$_CLASS_METHODS_AMSSubscriptionInviteTask
+ __OBJC_$_CLASS_PROP_LIST_AMSSubscriptionInviteTask
+ __OBJC_CLASS_PROTOCOLS_$_AMSSubscriptionInviteTask
+ ___113+[AMSFinanceActionResponse _handleGotoURL:taskInfo:gotoType:accountURL:tidContinue:retryOnSuccess:failOnDismiss:]_block_invoke
+ ___37-[AMSSubscriptionInviteTask _present]_block_invoke
+ ___42+[AMSSubscriptionInviteTask bagSubProfile]_block_invoke
+ ___49+[AMSSubscriptionInviteTask bagSubProfileVersion]_block_invoke
+ ___51-[AMSSubscriptionInviteTask _fetchSubscriptionInfo]_block_invoke
+ ___51-[AMSSubscriptionInviteTask _fetchSubscriptionInfo]_block_invoke_2
+ ___51-[AMSSubscriptionInviteTask _fetchSubscriptionInfo]_block_invoke_3
+ ___92-[AMSSubscriptionInviteTask _presentInterruptionWithOriginalTransactionId:subscriptionInfo:]_block_invoke
+ ___96+[AMSFinanceActionResponse _presentEngagementForURL:taskInfo:signatureResumption:failOnDismiss:]_block_invoke
+ ___block_descriptor_66_e8_32s40s48s_e44_"AMSPromise"24?0"AMSBoolean"8"NSError"16ls32l8s40l8s48l8
+ ___block_descriptor_80_e8_32s40s48s56s64s72s_e29_v24?0"NSArray"8"NSError"16ls32l8s40l8s48l8s56l8s64l8s72l8
+ ___swift_closure_destructor.178Tm
+ ___swift_closure_destructor.186Tm
+ ___swift_closure_destructor.285Tm
+ ___swift_memcpy160_8
+ __swift_FORCE_LOAD_$_swiftCoreLocation
+ __swift_FORCE_LOAD_$_swiftCoreLocation_$_AppleMediaServices
+ _associated conformance 18AppleMediaServices10HPKEParamsV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOSHAASQ
+ _associated conformance 18AppleMediaServices10HPKEParamsV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0E3KeyAAs23CustomStringConvertible
+ _associated conformance 18AppleMediaServices10HPKEParamsV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0E3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 18AppleMediaServices12HPKEEnvelopeV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOSHAASQ
+ _associated conformance 18AppleMediaServices12HPKEEnvelopeV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0E3KeyAAs23CustomStringConvertible
+ _associated conformance 18AppleMediaServices12HPKEEnvelopeV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0E3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 18AppleMediaServices12ProofingDataV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOSHAASQ
+ _associated conformance 18AppleMediaServices12ProofingDataV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0F3KeyAAs23CustomStringConvertible
+ _associated conformance 18AppleMediaServices12ProofingDataV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0F3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 18AppleMediaServices12UploadedDataV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOSHAASQ
+ _associated conformance 18AppleMediaServices12UploadedDataV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0F3KeyAAs23CustomStringConvertible
+ _associated conformance 18AppleMediaServices12UploadedDataV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0F3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 18AppleMediaServices16EncryptedMessageV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOSHAASQ
+ _associated conformance 18AppleMediaServices16EncryptedMessageV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0F3KeyAAs23CustomStringConvertible
+ _associated conformance 18AppleMediaServices16EncryptedMessageV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0F3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 18AppleMediaServices16UploadedDataInfoV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOSHAASQ
+ _associated conformance 18AppleMediaServices16UploadedDataInfoV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 18AppleMediaServices16UploadedDataInfoV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0G3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 18AppleMediaServices20DocumentUploadResultV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOSHAASQ
+ _associated conformance 18AppleMediaServices20DocumentUploadResultV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 18AppleMediaServices20DocumentUploadResultV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0G3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 18AppleMediaServices32AccountCachedServerDataFreshnessOSHAASQ
+ _associated conformance 18AppleMediaServices7AEADKeyV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOSHAASQ
+ _associated conformance 18AppleMediaServices7AEADKeyV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0E3KeyAAs23CustomStringConvertible
+ _associated conformance 18AppleMediaServices7AEADKeyV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLOs0E3KeyAAs28CustomDebugStringConvertible
+ _associated conformance SC11CKErrorCodeLeV10Foundation13CustomNSErrorSCs5Error
+ _associated conformance SC11CKErrorCodeLeV10Foundation21_BridgedStoredNSErrorSC0B0AcDP_8RawValueSYs17FixedWidthInteger
+ _associated conformance SC11CKErrorCodeLeV10Foundation21_BridgedStoredNSErrorSC0B0AcDP_AC06_ErrorB8Protocol
+ _associated conformance SC11CKErrorCodeLeV10Foundation21_BridgedStoredNSErrorSC0B0AcDP_SY
+ _associated conformance SC11CKErrorCodeLeV10Foundation21_BridgedStoredNSErrorSCAC06CustomF0
+ _associated conformance SC11CKErrorCodeLeV10Foundation21_BridgedStoredNSErrorSCAC26_ObjectiveCBridgeableError
+ _associated conformance SC11CKErrorCodeLeV10Foundation21_BridgedStoredNSErrorSCSH
+ _associated conformance SC11CKErrorCodeLeV10Foundation26_ObjectiveCBridgeableErrorSCs0F0
+ _associated conformance SC11CKErrorCodeLeVSHSCSQ
+ _associated conformance So11CKErrorCodeV10Foundation06_ErrorB8ProtocolSC01_D4TypeAcDP_AC21_BridgedStoredNSError
+ _associated conformance So11CKErrorCodeV10Foundation06_ErrorB8ProtocolSCSQ
+ _get_enum_tag_for_layout_string 18AppleMediaServices23AccountCachedServerDataC0G5EventO
+ _get_enum_tag_for_layout_string s6ResultOy18AppleMediaServices23AccountCachedServerDataC08CompleteH6UpdateVAE5ErrorOG
+ _lazyLoadFlag$CloudKit
+ _symbolic SDySS_____G 18AppleMediaServices7AEADKeyV
+ _symbolic SDySo10CKRecordIDC_____ySo0A0C______pGG_SDyAbCyytAF_pGGt s6ResultOsRi_zRi0_zrlE s5ErrorP
+ _symbolic SS______t 18AppleMediaServices7AEADKeyV
+ _symbolic Say_____G 18AppleMediaServices12UploadedDataV
+ _symbolic ScSy_____G 18AppleMediaServices23AccountCachedServerDataC0G5EventO
+ _symbolic So10CKRecordIDC_______pt s5ErrorP
+ _symbolic So11CKContainerC
+ _symbolic _____ 18AppleMediaServices10HPKEParamsV
+ _symbolic _____ 18AppleMediaServices10HPKEParamsV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____ 18AppleMediaServices12HPKEEnvelopeV
+ _symbolic _____ 18AppleMediaServices12HPKEEnvelopeV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____ 18AppleMediaServices12ProofingDataV
+ _symbolic _____ 18AppleMediaServices12ProofingDataV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____ 18AppleMediaServices12UploadedDataV
+ _symbolic _____ 18AppleMediaServices12UploadedDataV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____ 18AppleMediaServices16EncryptedMessageV
+ _symbolic _____ 18AppleMediaServices16EncryptedMessageV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____ 18AppleMediaServices16UploadedDataInfoV
+ _symbolic _____ 18AppleMediaServices16UploadedDataInfoV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____ 18AppleMediaServices17EncryptedDocumentV
+ _symbolic _____ 18AppleMediaServices20DocumentUploadResultV
+ _symbolic _____ 18AppleMediaServices20DocumentUploadResultV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____ 18AppleMediaServices23AccountCachedServerDataC0G5EventO
+ _symbolic _____ 18AppleMediaServices28DocumentUploadCloudContainerV
+ _symbolic _____ 18AppleMediaServices32AccountCachedServerDataFreshnessO
+ _symbolic _____ 18AppleMediaServices7AEADKeyV
+ _symbolic _____ 18AppleMediaServices7AEADKeyV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____ SC11CKErrorCodeLeV
+ _symbolic _____ So11CKErrorCodeV
+ _symbolic _____ So26AMSDocumentUploadRecipientV
+ _symbolic _____Sg 9CryptoKit3AESO3GCMO5NonceV
+ _symbolic ___________ySDy_____ABy__________GGAEGSgShyACGSgt 18AppleMediaServices23AccountCachedServerDataC21ObservationController33_F6A001C17FCEE4AD303229B86F02BD53LLC5StateV0H0V s6ResultOsRi_zRi0_zrlE AA0D8IdentityV AC0dG0V AC5ErrorO
+ _symbolic _____ySS_____G s18_DictionaryStorageC 18AppleMediaServices7AEADKeyV
+ _symbolic _____ySS______tG s23_ContiguousArrayStorageC 18AppleMediaServices7AEADKeyV
+ _symbolic _____ySo10CKRecordIDC_______ptG s23_ContiguousArrayStorageC s5ErrorP
+ _symbolic _____ySo10CKRecordIDC______pG s18_DictionaryStorageC s5ErrorP
+ _symbolic _____y_____G s22KeyedEncodingContainerV 18AppleMediaServices10HPKEParamsV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 18AppleMediaServices12HPKEEnvelopeV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 18AppleMediaServices12ProofingDataV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 18AppleMediaServices12UploadedDataV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 18AppleMediaServices16EncryptedMessageV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 18AppleMediaServices16UploadedDataInfoV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 18AppleMediaServices20DocumentUploadResultV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 18AppleMediaServices7AEADKeyV10CodingKeys33_CDD90C4264AD2AE8E776D6D4A6F22244LLO
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 18AppleMediaServices12UploadedDataV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 18AppleMediaServices17EncryptedDocumentV
+ _symbolic _____y______G ScS12ContinuationV 18AppleMediaServices23AccountCachedServerDataC0H5EventO
+ _symbolic _____y______G ScS8IteratorV 18AppleMediaServices23AccountCachedServerDataC0H5EventO
+ _symbolic _____y_______G ScS12ContinuationV11YieldResultO 18AppleMediaServices23AccountCachedServerDataC0J5EventO
+ _symbolic _____y_______G ScS12ContinuationV15BufferingPolicyO 18AppleMediaServices23AccountCachedServerDataC0J5EventO
+ _symbolic yyYbc11acknowledge_t
+ _type_layout_string 18AppleMediaServices10HPKEParamsV
+ _type_layout_string 18AppleMediaServices12HPKEEnvelopeV
+ _type_layout_string 18AppleMediaServices12ProofingDataV
+ _type_layout_string 18AppleMediaServices12UploadedDataV
+ _type_layout_string 18AppleMediaServices16EncryptedMessageV
+ _type_layout_string 18AppleMediaServices16UploadedDataInfoV
+ _type_layout_string 18AppleMediaServices17EncryptedDocumentV
+ _type_layout_string 18AppleMediaServices20DocumentUploadResultV
+ _type_layout_string 18AppleMediaServices23AccountCachedServerDataC0G5EventO
+ _type_layout_string 18AppleMediaServices28DocumentUploadCloudContainerV
+ _type_layout_string 18AppleMediaServices7AEADKeyV
+ _type_layout_string SC11CKErrorCodeLeV
- +[AMSFinanceActionResponse _presentEngagementForURL:taskInfo:signatureResumption:]
- -[AMSSubscriptionInviteTask _presentInterruptionWithOriginalTransactionId:]
- _OBJC_CLASS_$_DIDocUploadSession$lazyGOT$loadHelper_x8$for$_OUTLINED_FUNCTION_56+8
- _OBJC_CLASS_$_DIUploadAsset$lazyGOT$loadHelper_x2$for$_OUTLINED_FUNCTION_39+12
- ___75-[AMSSubscriptionInviteTask _presentInterruptionWithOriginalTransactionId:]_block_invoke
- ___82+[AMSFinanceActionResponse _presentEngagementForURL:taskInfo:signatureResumption:]_block_invoke
- ___98+[AMSFinanceActionResponse handleGotoURL:taskInfo:gotoType:accountURL:tidContinue:retryOnSuccess:]_block_invoke
- ___block_descriptor_65_e8_32s40s48s_e44_"AMSPromise"24?0"AMSBoolean"8"NSError"16ls32l8s40l8s48l8
- ___block_descriptor_72_e8_32s40s48s56s64s_e29_v24?0"NSArray"8"NSError"16ls32l8s40l8s48l8s56l8s64l8
- ___swift_closure_destructor.172Tm
- ___swift_closure_destructor.176Tm
- ___swift_closure_destructor.180Tm
- ___swift_closure_destructor.279Tm
- _symbolic ScSy_____y__________GG s6ResultOsRi_zRi0_zrlE 18AppleMediaServices23AccountCachedServerDataC08CompleteH6UpdateV AE5ErrorO
- _symbolic ___________ySDy_____ABy__________GGAEGShyACGSgt 18AppleMediaServices23AccountCachedServerDataC21ObservationController33_F6A001C17FCEE4AD303229B86F02BD53LLC5StateV0H0V s6ResultOsRi_zRi0_zrlE AA0D8IdentityV AC0dG0V AC5ErrorO
- _symbolic _____y_____y__________G_G ScS12ContinuationV s6ResultOsRi_zRi0_zrlE 18AppleMediaServices23AccountCachedServerDataC08CompleteI6UpdateV AG5ErrorO
- _symbolic _____y_____y__________G_G ScS8IteratorV s6ResultOsRi_zRi0_zrlE 18AppleMediaServices23AccountCachedServerDataC08CompleteI6UpdateV AG5ErrorO
- _symbolic _____y_____y__________G__G ScS12ContinuationV11YieldResultO s0C0OsRi_zRi0_zrlE 18AppleMediaServices23AccountCachedServerDataC08CompleteJ6UpdateV AI5ErrorO
- _symbolic _____y_____y__________G__G ScS12ContinuationV15BufferingPolicyO s6ResultOsRi_zRi0_zrlE 18AppleMediaServices23AccountCachedServerDataC08CompleteK6UpdateV AI5ErrorO
- _type_layout_string SC12AMSErrorCodeLeV
CStrings:
+ " records after error: "
+ "%{public}@No presentationDelegate set, falling back to the system alert to present the server's dialog"
+ "%{public}@Subscription check failed: %{public}@"
+ "4E4F0B5E-539A-4EF0-8062-C3255C2902BF"
+ "AMSUseDocumentUploadDevelopmentEnvironment"
+ "APPLE-HPKE-KW-v1"
+ "Certificate fetch response was not in correct format"
+ "Certificate response did not contain certificates"
+ "Certificate response did not contain certificates array"
+ "Certificates was empty"
+ "Could not check the subscription"
+ "Could not read public key from certificate"
+ "Data changed in the daemon. New observations wait for a refetch."
+ "DocumentUploadCloudContainer:"
+ "DocumentUploadCloudContainer: ["
+ "Failed to fetch OIDs, using fallback: "
+ "Failed to save documents to CloudKit"
+ "Invalid document upload recipient"
+ "Missing intermediate certificates"
+ "Missing leaf certificate"
+ "No presentation delegate to handle authentication request"
+ "Server did not return subscription info"
+ "ServicesConversationUI"
+ "StandaloneChat"
+ "Starting task in process with recipient: "
+ "Uploading documents to SDS"
+ "back_of_identity_document"
+ "com.apple.ist.aml.ageassurance"
+ "detached"
+ "documentUploadOIDs"
+ "front_of_identity_document"
+ "getGroupSubscriptionInfo"
+ "infoHash"
+ "originalTransactionId"
+ "paymentSheetResponse"
+ "pkEm"
+ "pkRHash"
+ "pub_key_hash"
+ "reportPaymentSheet"
+ "sdsEncryptedData"
+ "seed"
- "<private>"
- "IDV certificate fetch response was not in correct format"
- "IDV response did not contain certificates"
- "Starting task in process"
```
