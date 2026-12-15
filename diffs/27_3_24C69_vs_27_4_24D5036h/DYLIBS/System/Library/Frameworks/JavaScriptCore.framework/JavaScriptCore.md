## JavaScriptCore

> `/System/Library/Frameworks/JavaScriptCore.framework/JavaScriptCore`

```diff

-626.1.17.10.7
-  __TEXT.__text: 0x237a07c
+626.2.3.10.3
+  __TEXT.__text: 0x2389960
   __TEXT.__jsc_int: 0x68cf8
   __TEXT.__objc_methlist: 0xb9c
-  __TEXT.__const: 0xa8b14
+  __TEXT.__const: 0xa8aa4
   __TEXT.__dlsym_cstr: 0x34
-  __TEXT.__cstring: 0x1097d9
+  __TEXT.__cstring: 0x105c81
   __TEXT.__oslogstring: 0xad5
   __TEXT.__gcc_except_tab: 0x29d8
   __TEXT.__ustring: 0x10
-  __TEXT.__unwind_info: 0x1f650
+  __TEXT.__unwind_info: 0x1f520
   __TEXT.__eh_frame: 0x300
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_superrefs: 0x40
   __DATA_CONST.__jsc_ops: 0x1c60
   __DATA_CONST.__got: 0x280
-  __AUTH_CONST.__const: 0x3d778
+  __AUTH_CONST.__const: 0x3d7a0
   __AUTH_CONST.__cfstring: 0x10c0
   __AUTH_CONST.__objc_const: 0xdf8
   __AUTH_CONST.__weak_auth_got: 0x18

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 39347
-  Symbols:   48154
-  CStrings:  25020
+  Functions: 39274
+  Symbols:   48087
+  CStrings:  25019
 
Symbols:
+ __ZN3JSC10ASTBuilder19createAssignResolveERKNS_15JSTokenLocationERKNS_10IdentifierEPNS_14ExpressionNodeERKNS_14JSTextPositionESB_SB_NS_17AssignmentContextE
+ __ZN3JSC11MarkedSpace9freeBlockEPNS_11MarkedBlock6HandleE
+ __ZN3JSC11PutByStatusC2ERKNS_12PutByVariantE
+ __ZN3JSC12allocateCellINS_10JSFunctionEEEPvRNS_2VMEm
+ __ZN3JSC12allocateCellINS_15JSAsyncFunctionEEEPvRNS_2VMEm
+ __ZN3JSC12allocateCellINS_23JSGenericTypedArrayViewINS_11Int8AdaptorEEEEEPvRNS_2VMEm
+ __ZN3JSC14BlockDirectory19didFinishUsingBlockERN3WTF14AbstractLockerEPNS_11MarkedBlock6HandleE
+ __ZN3JSC15JSAsyncFunction43createWithInvalidatedReallocationWatchpointERNS_2VMEPNS_14JSGlobalObjectEPNS_18FunctionExecutableEPNS_7JSScopeEPNS_9StructureE
+ __ZN3JSC17BytecodeGenerator31initializeVarLexicalEnvironmentEiPNS_11SymbolTableEb
+ __ZN3JSC17PreciseAllocation24reuseForLowerTierPreciseEv
+ __ZN3JSC21BytecodeGeneratorBaseINS_17JSGeneratorTraitsEE11writeOpcodeILNS_10OpcodeSizeE1EJNS_15VirtualRegisterES5_S5_jjEEEvNS_8OpcodeIDEDpT0_
+ __ZN3JSC23JSGenericTypedArrayViewINS_13Uint16AdaptorEE20createWithFastVectorEPNS_14JSGlobalObjectEPNS_9StructureEmPv
+ __ZN3JSC32speculationFromValueForProfilingENS_7JSValueE
+ __ZN3JSC3DFG14ByteCodeParser10addToGraphEPNS0_4NodeE
+ __ZN3JSC3DFG14SpeculativeJIT20compileMultiPutByValEPNS0_4NodeE
+ __ZN3JSC3DFG19AbstractInterpreterINS0_19AtTailAbstractStateEE12forAllValuesINS0_13AbstractValue19TransitionsObserverEEEvjRT_
+ __ZN3JSC3DFG19AbstractInterpreterINS0_20InPlaceAbstractStateEE12forAllValuesINS0_13AbstractValue18TransitionObserverEEEvjRT_
+ __ZN3JSC3DFG19AbstractInterpreterINS0_20InPlaceAbstractStateEE13booleanResultEPNS0_4NodeERNS0_13AbstractValueE
+ __ZN3JSC3DFG21newTypedArrayWithSizeINS_23JSGenericTypedArrayViewINS_13Uint16AdaptorEEEEEPcPNS_14JSGlobalObjectERNS_2VMEPNS_9StructureElS5_
+ __ZN3JSC3DFG4Node25convertToMultiGetByOffsetEPNS0_20MultiGetByOffsetDataE
+ __ZN3JSC8JSCalleeC2ERNS_2VMEPNS_7JSScopeEPNS_9StructureE
+ __ZN3JSC8JSObject27createInitialForValueAndSetERNS_2VMEjNS_7JSValueE
+ __ZN3WTF11PrintStream10atomicallyIZN3JSC11MarkedBlock6Handle16specializedSweepILb1ELNS4_9EmptyModeE0ELNS4_9SweepModeE1ELNS4_20SweepDestructionModeE1ELNS4_12ScribbleModeE0ELNS4_18NewlyAllocatedModeE1ELNS4_9MarksModeE1ENS2_18DefaultDestroyFuncEEEvPNS2_8FreeListES6_S7_S8_S9_SA_SB_RKT6_EUlRS0_E_EEvRKT_
+ __ZN3WTF11PrintStream10atomicallyIZN3JSC11MarkedBlock6Handle16specializedSweepILb1ELNS4_9EmptyModeE0ELNS4_9SweepModeE1ELNS4_20SweepDestructionModeE1ELNS4_12ScribbleModeE0ELNS4_18NewlyAllocatedModeE1ELNS4_9MarksModeE1ENS2_31JSDestructibleObjectDestroyFuncEEEvPNS2_8FreeListES6_S7_S8_S9_SA_SB_RKT6_EUlRS0_E_EEvRKT_
+ __ZN3WTF11PrintStream10atomicallyIZN3JSC3FTL10canCompileERNS2_3DFG5GraphEE3$_1EEvRKT_
+ __ZN3WTF12VectorBufferIN3JSC2B33Air3ArgELm2ENS_10FastMallocEE14allocateBufferILNS_13FailureActionE0EEEbm
+ __ZN3WTF12VectorBufferIN3JSC2B33Air4InstELm0ENS_10FastMallocEE5adoptEOS6_
+ __ZN3WTF13toUTF8CStringIJA17_cEEENS_19CStringWithEncodingIDuEEDpRKT_
+ __ZN3WTF13toUTF8CStringIJA38_cEEENS_19CStringWithEncodingIDuEEDpRKT_
+ __ZN3WTF6VectorINS_17CompletionHandlerIFvvEEELm0ENS_15CrashOnOverflowELm16ENS_10FastMallocEE15reserveCapacityILNS_13FailureActionE0EEEbm
+ __ZN3WTF6VectorINS_17CompletionHandlerIFvvEEELm0ENS_15CrashOnOverflowELm16ENS_10FastMallocEED2Ev
+ __ZN3WTF7HashMapIN3JSC12PrototypeKeyEPNS1_9StructureENS_11DefaultHashIS2_EENS_10HashTraitsIS2_EENS7_IS4_EENS_15HashTableTraitsELNS_17ShouldValidateKeyE0ENS_10FastMallocEE9inlineSetIRKS2_RS4_EENS_18HashTableAddResultINS_17HashTableIteratorINS_9HashTableIS2_NS_12KeyValuePairIS2_S4_EENS_24KeyValuePairKeyExtractorISM_EES6_NSD_18KeyValuePairTraitsES8_SC_EES2_SM_SO_S6_SP_S8_EEEEOT_OT0_
+ __ZN3WTF9HashTableIN3JSC3DFG20PromotedHeapLocationENS_12KeyValuePairIS3_NS2_12AvailabilityEEENS_24KeyValuePairKeyExtractorIS6_EENS_11DefaultHashIS3_EENS_7HashMapIS3_S5_SA_NS_10HashTraitsIS3_EENSC_IS5_EENS_15HashTableTraitsELNS_17ShouldValidateKeyE0ENS_10FastMallocEE18KeyValuePairTraitsESD_SH_EaSERKSK_
+ __ZN3WTF9HashTableIPN3JSC3DFG4NodeENS_12KeyValuePairIS4_NS2_12_GLOBAL__N_110AllocationEEENS_24KeyValuePairKeyExtractorIS8_EENS_11DefaultHashIS4_EENS_7HashMapIS4_S7_SC_NS_10HashTraitsIS4_EENSE_IS7_EENS_15HashTableTraitsELNS_17ShouldValidateKeyE0ENS_10FastMallocEE18KeyValuePairTraitsESF_SJ_ED1Ev
+ __ZN3WTFL16machTimebaseInfoEv
+ __ZN3WTFL24sdkAlignedBehaviorsValueEv
+ __ZN7bmalloc10SystemHeap8scavengeEv
+ __ZNSt3__119__partial_sort_implB9sqn220106INS_15_RangeAlgPolicyERNS_6ranges4lessEPPN3JSC2B35ValueES9_EET1_SA_SA_T2_OT0_
+ ___PRETTY_FUNCTION__._ZN3JSC3DFG12defaultFlagsENS0_8NodeTypeE
+ ___PRETTY_FUNCTION__._ZN3WTF6VectorIPN3JSC19InlineWatchpointSetELm0ENS_15CrashOnOverflowELm16ENS_10FastMallocEE8growImplILNS_13FailureActionE1EEEbm
+ _pas_scavenger_clear_all_caches_except_remote_tlcs
+ _pas_segregated_page_get_num_committed_granules
+ _pas_thread_local_cache_layout_node_prepare_to_decommit
+ _pas_thread_local_cache_shrink
- __ZN3JSC10AccessCase13createReplaceERNS_2VMEPNS_6JSCellENS_19CacheableIdentifierEiPNS_9StructureEb
- __ZN3JSC11InByVariantD1Ev
- __ZN3JSC11MarkedBlock6Handle16specializedSweepILb1ELNS1_9EmptyModeE0ELNS1_9SweepModeE1ELNS1_20SweepDestructionModeE1ELNS1_12ScribbleModeE0ELNS1_18NewlyAllocatedModeE1ELNS1_9MarksModeE1ENS_31JSDestructibleObjectDestroyFuncEEEvPNS_8FreeListES3_S4_S5_S6_S7_S8_RKT6_
- __ZN3JSC11MarkedSpace11sweepBlocksEv
- __ZN3JSC11MarkedSpace6shrinkEv
- __ZN3JSC12OpCreateThis8emitImplILNS_10OpcodeSizeE2ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterES6_jj
- __ZN3JSC12OpCreateThis8emitImplILNS_10OpcodeSizeE4ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterES6_jj
- __ZN3JSC15AssemblyHelpers33emitAllocateJSObjectWithKnownSizeINS_23JSGenericTypedArrayViewINS_13Uint16AdaptorEEENS_3DFG14SpeculativeJIT13TrustedImmPtrES7_EEvRNS_2VMENS_14ARM64Registers10RegisterIDET0_T1_SB_SB_RNS_22AbstractMacroAssemblerINS_15ARM64EAssemblerEE8JumpListEmNS0_20SlowAllocationResultE
- __ZN3JSC15DeleteByVariantD1Ev
- __ZN3JSC15DeleteByVariantaSERKS0_
- __ZN3JSC15typeOfDoubleAbsEy
- __ZN3JSC15typeOfDoublePowEyy
- __ZN3JSC15typeOfDoubleSumEyy
- __ZN3JSC17OpCreateGenerator8emitImplILNS_10OpcodeSizeE2ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterES6_j
- __ZN3JSC17OpCreateGenerator8emitImplILNS_10OpcodeSizeE4ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterES6_j
- __ZN3JSC17OpSetPrivateBrand8emitImplILNS_10OpcodeSizeE2ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterES6_j
- __ZN3JSC17OpSetPrivateBrand8emitImplILNS_10OpcodeSizeE4ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterES6_j
- __ZN3JSC18IncrementalSweeper12stopSweepingEv
- __ZN3JSC18typeOfDoubleMinMaxEyy
- __ZN3JSC19typeOfDoubleProductEyy
- __ZN3JSC20typeOfDoubleBinaryOpEyy
- __ZN3JSC20typeOfDoubleIncOrDecEy
- __ZN3JSC20typeOfDoubleNegationEy
- __ZN3JSC20typeOfDoubleQuotientEyy
- __ZN3JSC20typeOfDoubleRoundingEy
- __ZN3JSC21MacroAssemblerCodeRefILN3WTF6PtrTagE1427EEaSILS2_18410EEERS3_RKNS0_IXT_EEE
- __ZN3JSC22typeOfDoubleDifferenceEyy
- __ZN3JSC23OpCreateClonedArguments8emitImplILNS_10OpcodeSizeE2ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterE
- __ZN3JSC23OpCreateClonedArguments8emitImplILNS_10OpcodeSizeE4ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterE
- __ZN3JSC23OpCreateDirectArguments8emitImplILNS_10OpcodeSizeE2ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterE
- __ZN3JSC23OpCreateDirectArguments8emitImplILNS_10OpcodeSizeE4ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterE
- __ZN3JSC23OpCreateScopedArguments8emitImplILNS_10OpcodeSizeE2ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterES6_
- __ZN3JSC23OpCreateScopedArguments8emitImplILNS_10OpcodeSizeE4ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterES6_
- __ZN3JSC26BranchCompactionLinkBufferD2Ev
- __ZN3JSC26HandlerPropertyInlineCache19clearInlinedHandlerEPNS_9CodeBlockE
- __ZN3JSC27OpNewAsyncFunctionGenerator8emitImplILNS_10OpcodeSizeE2ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterE
- __ZN3JSC27OpNewAsyncFunctionGenerator8emitImplILNS_10OpcodeSizeE4ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterE
- __ZN3JSC2B33Air6Greedy13RegisterRange19forEachConflictImplIZNS2_15GreedyAllocator22trySplitAroundClobbersILNS0_4BankE1EEEbNS1_3TmpERNS2_7TmpDataEEUlRT_E0_EEN3WTF15IterationStatusERNSE_11IntervalSetIjS8_Lm3EEERKNS2_9LiveRangeERKSB_
- __ZN3JSC33OpCreateGeneratorFrameEnvironment8emitImplILNS_10OpcodeSizeE2ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterES6_S6_S6_
- __ZN3JSC33OpCreateGeneratorFrameEnvironment8emitImplILNS_10OpcodeSizeE4ELb1ENS_17BytecodeGeneratorEEEbPT1_NS_15VirtualRegisterES6_S6_S6_
- __ZN3JSC3DFG11PhiChildren30forAllTransitiveIncomingValuesIZNS0_19AbstractInterpreterINS0_19AtTailAbstractStateEE14executeEffectsEjPNS0_4NodeEEUlS7_E_EEvS7_RKT_
- __ZN3JSC3DFG11PhiChildren30forAllTransitiveIncomingValuesIZNS0_20ConstantFoldingPhase13foldConstantsEPNS0_10BasicBlockEEUlPNS0_4NodeEE_EEvS7_RKT_
- __ZN3JSC3DFG13AbstractValue16filterArrayModesEjy
- __ZN3JSC3DFG13AbstractValue3setERNS0_5GraphERKS1_
- __ZN3JSC3DFG13typeFilterForENS0_11FlushFormatE
- __ZN3JSC3DFG14ByteCodeParser18handleIteratorOpenEPKNS_15BaseInstructionINS_14JSOpcodeTraitsEEENS_13BytecodeIndexE
- __ZN3JSC3DFG14ByteCodeParser9linkBlockEPNS0_10BasicBlockERN3WTF6VectorIS3_Lm0ENS4_15CrashOnOverflowELm16ENS4_10FastMallocEEE
- __ZN3JSC3DFG14SpeculativeJIT13callOperationIPFNS_24ExceptionOperationResultIPNS_6JSCellEEEPNS_14JSGlobalObjectEPvjENS_14ARM64Registers10RegisterIDEJNS0_11JITCompiler16LinkableConstantENS1_13TrustedImmPtrEjEEENS_22AbstractMacroAssemblerINS_15ARM64EAssemblerEE4CallET_T0_DpT1_
- __ZN3JSC3DFG19AbstractInterpreterINS0_19AtTailAbstractStateEE12forAllValuesINS0_13AbstractValue18TransitionObserverEEEvjRT_
- __ZN3JSC3DFG19AbstractInterpreterINS0_19AtTailAbstractStateEE13filterByValueINS0_4EdgeEEENS0_16FiltrationResultET_NS0_11FrozenValueE
- __ZN3JSC3DFG19AbstractInterpreterINS0_19AtTailAbstractStateEE16setTupleConstantEPNS0_4NodeEjNS0_11FrozenValueE
- __ZN3JSC3DFG19AbstractInterpreterINS0_19AtTailAbstractStateEE18observeTransitionsEjRKN3WTF6VectorINS0_10TransitionELm3ENS4_15CrashOnOverflowELm16ENS4_10FastMallocEEE
- __ZN3JSC3DFG19AbstractInterpreterINS0_19AtTailAbstractStateEE27executeDoubleUnaryOpEffectsIZNS3_14executeEffectsEjPNS0_4NodeEEUldE0_EEvS6_RKT_
- __ZN3JSC3DFG19AbstractInterpreterINS0_19AtTailAbstractStateEE27executeDoubleUnaryOpEffectsIZNS3_14executeEffectsEjPNS0_4NodeEEUldE1_EEvS6_RKT_
- __ZN3JSC3DFG19AbstractInterpreterINS0_19AtTailAbstractStateEE27executeDoubleUnaryOpEffectsIZNS3_14executeEffectsEjPNS0_4NodeEEUldE_EEvS6_RKT_
- __ZN3JSC3DFG19AbstractInterpreterINS0_19AtTailAbstractStateEE6filterERNS0_13AbstractValueEy
- __ZN3JSC3DFG19AbstractInterpreterINS0_20InPlaceAbstractStateEE13filterByValueINS0_4EdgeEEENS0_16FiltrationResultET_NS0_11FrozenValueE
- __ZN3JSC3DFG19AbstractInterpreterINS0_20InPlaceAbstractStateEE18observeTransitionsEjRKN3WTF6VectorINS0_10TransitionELm3ENS4_15CrashOnOverflowELm16ENS4_10FastMallocEEE
- __ZN3JSC3DFG19AbstractInterpreterINS0_20InPlaceAbstractStateEE6filterERNS0_13AbstractValueEy
- __ZN3JSC3DFG19AtTailAbstractState18createValueForNodeENS0_18NodeFlowProjectionE
- __ZN3JSC3DFG20ConstantFoldingPhase18emitDeleteByOffsetEjPNS0_4NodeERKNS0_13AbstractValueERKNS_15DeleteByVariantEj
- __ZN3JSC3DFG4Node24isSymmetricBinaryUseKindENS0_7UseKindES2_
- __ZN3JSC3DFG4Node9successorEj
- __ZN3JSC3DFG5Graph12isSafeToLoadEPNS_8JSObjectEi
- __ZN3JSC3DFG5Graph15watchConditionsERKNS_26ObjectPropertyConditionSetE
- __ZN3JSC3DFG5Graph18tryGetFoldableViewENS_7JSValueE
- __ZN3JSC3DFG5Graph22tryGetConstantPropertyERKNS0_13AbstractValueEi
- __ZN3JSC3DFG5Graph24inferredValueForPropertyERKNS0_13AbstractValueERKNS0_22RegisteredStructureSetEiNS0_21StructureClobberStateE
- __ZN3JSC3DFG5Graph26regExpFirstCharacterBitmapEPNS_6RegExpENS_28FirstCharacterFilterPositionE
- __ZN3JSC3FTL12_GLOBAL__N_112LowerDFGToB313speculateMiscENS_3DFG4EdgeE
- __ZN3JSC3FTL12_GLOBAL__N_112LowerDFGToB314allocateObjectINS_7JSArrayENS_3DFG19RegisteredStructureEEEPNS_2B35ValueET0_S9_PNS7_10BasicBlockE
- __ZN3JSC3FTL12_GLOBAL__N_112LowerDFGToB318compileLoadVarargsEv
- __ZN3JSC3FTL12_GLOBAL__N_112LowerDFGToB320compileDoubleAsInt32Ev
- __ZN3JSC3FTL12_GLOBAL__N_112LowerDFGToB320compileVarargsLengthEv
- __ZN3JSC3FTL12_GLOBAL__N_112LowerDFGToB323compileRegExpExecStickyEv
- __ZN3JSC6ParserINS_5LexerIhEEE19parseThrowStatementINS_13SyntaxCheckerEEENT_9StatementERS6_
- __ZN3JSC8JSObject18createInitialInt32ERNS_2VMEj
- __ZN3JSC8OperandsIbN3WTF13FastBitVectorEE7operandENS_7OperandE
- __ZN3WTF13tryMakeStringIJNS_12ASCIILiteralENS_10AtomStringES1_NS_6StringES1_EEES3_DpRKT_
- __ZN3WTF13tryMakeStringIJNS_12ASCIILiteralENS_10AtomStringES1_NS_6StringES1_S3_S1_EEES3_DpRKT_
- __ZN3WTF13tryMakeStringIJNS_12ASCIILiteralENS_10AtomStringES1_PN3JSC8JSStringES1_EEENS_6StringEDpRKT_
- __ZN3WTF17HashMapTranslatorINS_7HashMapIPN3JSC3DFG4NodeENS_6VectorINS3_20PromotedHeapLocationELm0ENS_15CrashOnOverflowELm16ENS_10FastMallocEEENS_11DefaultHashIS5_EENS_10HashTraitsIS5_EENSD_ISA_EENS_15HashTableTraitsELNS_17ShouldValidateKeyE0ES9_E18KeyValuePairTraitsESC_E9translateIRKS5_NS_12KeyValuePairIS5_SA_EEZNSI_9inlineAddISN_SA_EENS_18HashTableAddResultINS_17HashTableIteratorINS_9HashTableIS5_SP_NS_24KeyValuePairKeyExtractorISP_EESC_SJ_SE_S9_EES5_SP_SV_SC_SJ_SE_EEEEOT_OT0_EUlvE_EEvRS11_S10_RKT1_
- __ZN3WTF20BumpPointerAllocator13stopAllocatorEv
- __ZN3WTF20VectorTypeOperationsINSt3__14pairIN3JSC10IdentifierENS_6RefPtrINS3_10RegisterIDENS_12RawPtrTraitsIS6_EENS_21DefaultRefDerefTraitsIS6_EEEEEEE8destructEPSC_SE_
- __ZN3WTF23SequesteredImmortalHeapC2Ev
- __ZN3WTF28stringTypeAdapterAccumulatorIDsNS_17StringTypeAdapterIPN3JSC8JSStringEEEJNS1_INS_12ASCIILiteralEEES5_S7_EEEvNSt3__14spanIT_Lm18446744073709551615EEET0_DpT1_
- __ZN3WTF6VectorINS_3RefI14OpaqueJSStringNS_12RawPtrTraitsIS2_EENS_21DefaultRefDerefTraitsIS2_EEEELm0ENS_15CrashOnOverflowELm16ENS_10FastMallocEED2Ev
- __ZN3WTF7HashMapIPN3JSC3DFG4NodeENS_6VectorINS2_20PromotedHeapLocationELm0ENS_15CrashOnOverflowELm16ENS_10FastMallocEEENS_11DefaultHashIS4_EENS_10HashTraitsIS4_EENSC_IS9_EENS_15HashTableTraitsELNS_17ShouldValidateKeyE0ES8_E3addIS9_EENS_18HashTableAddResultINS_17HashTableIteratorINS_9HashTableIS4_NS_12KeyValuePairIS4_S9_EENS_24KeyValuePairKeyExtractorISN_EESB_NSH_18KeyValuePairTraitsESD_S8_EES4_SN_SP_SB_SQ_SD_EEEERKS4_OT_
- __ZNK3JSC10CodeOrigin11stackOffsetEv
- __ZNK3JSC12StructureSet11markIfCheapINS_19AbstractSlotVisitorEEEvRT_
- __ZNK3JSC3DFG13AbstractValue8containsENS0_19RegisteredStructureE
- __ZNK3JSC3DFG20MultiPutByOffsetData16writesStructuresEv
- __ZNK3JSC3DFG22StructureAbstractValue15isNotSubClassOfEPKNS_9ClassInfoE
- __ZNK3WTF10TinyPtrSetIN3JSC3DFG19RegisteredStructureEE7forEachIZNS2_13safeToExecuteINS2_19AtTailAbstractStateEEEbRT_RNS2_5GraphEPNS2_4NodeEbEUlS3_E_EEvRKS8_
- __ZNK3WTF10TinyPtrSetIN3JSC3DFG19RegisteredStructureEE7forEachIZNS2_19AbstractInterpreterINS2_19AtTailAbstractStateEE14executeEffectsEjPNS2_4NodeEEUlS3_E0_EEvRKT_
- __ZNK3WTF10TinyPtrSetIN3JSC3DFG19RegisteredStructureEE7forEachIZNS2_19AbstractInterpreterINS2_19AtTailAbstractStateEE14executeEffectsEjPNS2_4NodeEEUlS3_E1_EEvRKT_
- __ZNK3WTF10TinyPtrSetIN3JSC3DFG19RegisteredStructureEE7forEachIZNS2_19AbstractInterpreterINS2_19AtTailAbstractStateEE14executeEffectsEjPNS2_4NodeEEUlS3_E2_EEvRKT_
- __ZNK3WTF10TinyPtrSetIN3JSC3DFG19RegisteredStructureEE7forEachIZNS2_19AbstractInterpreterINS2_19AtTailAbstractStateEE14executeEffectsEjPNS2_4NodeEEUlS3_E3_EEvRKT_
- __ZNK3WTF10TinyPtrSetIN3JSC3DFG19RegisteredStructureEE7forEachIZNS2_19AbstractInterpreterINS2_19AtTailAbstractStateEE14executeEffectsEjPNS2_4NodeEEUlS3_E_EEvRKT_
- __ZNK3WTF10TinyPtrSetIN3JSC3DFG19RegisteredStructureEE7forEachIZNS2_20ConstantFoldingPhase13foldConstantsEPNS2_10BasicBlockEEUlS3_E3_EEvRKT_
- __ZNK3WTF10TinyPtrSetIN3JSC3DFG19RegisteredStructureEE7forEachIZNS2_20ConstantFoldingPhase40tryFoldDefineDataPropertyToPutByIdDirectEPNS2_4NodeEjEUlS3_E_EEvRKT_
- __ZNK3WTF7HashMapIPN3JSC15InlineCallFrameEPNS1_2B35ValueENS_11DefaultHashIS3_EENS_18NullableHashTraitsIS3_EENS_10HashTraitsIS6_EENS_15HashTableTraitsELNS_17ShouldValidateKeyE0ENS_10FastMallocEE3getINS_22IdentityHashTranslatorINSG_18KeyValuePairTraitsES8_EES3_EES6_RKT0_
- __ZNK3WTF7HashMapIPN3JSC3DFG4NodeENS_7HashSetIS4_NS_11DefaultHashIS4_EENS_10HashTraitsIS4_EENS_15HashTableTraitsELNS_17ShouldValidateKeyE0EEES7_S9_NS8_ISC_EESA_LSB_0ENS_10FastMallocEE3getINS_22IdentityHashTranslatorINSF_18KeyValuePairTraitsES7_EES4_EESC_RKT0_
- __ZNK3WTF9HashTableIPN3JSC3DFG4NodeENS_12KeyValuePairIS4_NS2_15AvailabilityMapEEENS_24KeyValuePairKeyExtractorIS7_EENS_11DefaultHashIS4_EENS_7HashMapIS4_S6_SB_NS_10HashTraitsIS4_EENSD_IS6_EENS_15HashTableTraitsELNS_17ShouldValidateKeyE0ENS_10FastMallocEE18KeyValuePairTraitsESE_SI_E8containsINS_22IdentityHashTranslatorISK_SB_EELSH_0ES4_EEbRKT1_
- __ZZN3JSC3DFG12_GLOBAL__N_125ArgumentsEliminationPhase29eliminateCandidatesThatEscapeEvENKUlNS0_9ArrayModeENS0_4EdgeEPNS0_4NodeEE_clES3_S4_S6_
- __ZZN3JSC3DFG29PreciseLocalClobberizeAdaptorIZNS0_12_GLOBAL__N_120PutStackSinkingPhase3runEvEUlNS_7OperandEE3_ZNS3_3runEvEUlS4_E4_ZNS3_3runEvEUlS4_NS0_8LazyNodeEE1_E7readTopEvENKUlPNS_15InlineCallFrameEjE_clESB_j
- ___PRETTY_FUNCTION__._ZN3JSC17ConservativeRoots14genericAddSpanINS_13DummyMarkHookEEEvPvS3_RT_
- ___PRETTY_FUNCTION__._ZN3JSC3DFG5Graph18assertIsRegisteredEPNS_9StructureE
- ___PRETTY_FUNCTION__._ZN3JSC8JSObject22ensureArrayStorageSlowERNS_2VME
- _pas_bitfit_directory_view_did_become_empty_at_index
- _pas_dyld_is_libsystem_initialized
CStrings:
+ "/^sdk/usr/local/include/WebKitAdditions/JITCageAdditions.h"
+ "/^sdk/usr/local/include/wtf/Assertions.h"
+ "/^sdk/usr/local/include/wtf/Box.h"
+ "/^sdk/usr/local/include/wtf/CheckedArithmetic.h"
+ "/^sdk/usr/local/include/wtf/CheckedPtr.h"
+ "/^sdk/usr/local/include/wtf/CheckedRef.h"
+ "/^sdk/usr/local/include/wtf/ConcurrentPtrHashSet.h"
+ "/^sdk/usr/local/include/wtf/Deque.h"
+ "/^sdk/usr/local/include/wtf/Dominators.h"
+ "/^sdk/usr/local/include/wtf/FastBitVector.h"
+ "/^sdk/usr/local/include/wtf/HashTable.h"
+ "/^sdk/usr/local/include/wtf/IndexMap.h"
+ "/^sdk/usr/local/include/wtf/InlineMap.h"
+ "/^sdk/usr/local/include/wtf/IntervalSet.h"
+ "/^sdk/usr/local/include/wtf/LEBDecoder.h"
+ "/^sdk/usr/local/include/wtf/LazyRef.h"
+ "/^sdk/usr/local/include/wtf/LazyUniqueRef.h"
+ "/^sdk/usr/local/include/wtf/LockAlgorithmInlines.h"
+ "/^sdk/usr/local/include/wtf/Markable.h"
+ "/^sdk/usr/local/include/wtf/NaturalLoops.h"
+ "/^sdk/usr/local/include/wtf/RedBlackTree.h"
+ "/^sdk/usr/local/include/wtf/RefCounted.h"
+ "/^sdk/usr/local/include/wtf/RefPtr.h"
+ "/^sdk/usr/local/include/wtf/RobinHoodHashTable.h"
+ "/^sdk/usr/local/include/wtf/SequesteredAllocator.h"
+ "/^sdk/usr/local/include/wtf/SequesteredImmortalHeap.h"
+ "/^sdk/usr/local/include/wtf/SinglyLinkedListWithTail.h"
+ "/^sdk/usr/local/include/wtf/StdLibExtras.h"
+ "/^sdk/usr/local/include/wtf/ThreadSafeWeakHashSet.h"
+ "/^sdk/usr/local/include/wtf/ThreadSafeWeakPtr.h"
+ "/^sdk/usr/local/include/wtf/TypeCasts.h"
+ "/^sdk/usr/local/include/wtf/Vector.h"
+ "/^sdk/usr/local/include/wtf/WeakPtr.h"
+ "/^sdk/usr/local/include/wtf/WeakRef.h"
+ "/^sdk/usr/local/include/wtf/text/StringBuilder.h"
+ "/^sdk/usr/local/include/wtf/text/StringCommon.h"
+ "/^sdk/usr/local/include/wtf/text/StringConcatenate.h"
+ "/^sdk/usr/local/include/wtf/text/StringImpl.h"
+ "CallOptimizationResult JSC::DFG::ByteCodeParser::handleIntrinsicCall(Node *, Operand, CallVariant, Intrinsic, int, int, BytecodeIndex, NodeType, InlineCallFrame::Kind, CodeSpecializationKind, SpeculatedType, const ChecksFunctor &) [ChecksFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2348:39)]"
+ "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22098:45), F2 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22104:42)]"
+ "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22135:49), F2 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22138:46)]"
+ "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22158:49), F2 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22161:46)]"
+ "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22177:45), F2 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22181:42)]"
+ "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22206:45), F2 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22210:42)]"
+ "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22235:45), F2 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22239:42)]"
+ "auto JSC::DFG::ByteCodeParser::handleIntrinsicCall(Node *, Operand, CallVariant, Intrinsic, int, int, BytecodeIndex, NodeType, InlineCallFrame::Kind, CodeSpecializationKind, SpeculatedType, const (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2348:39) &)::(anonymous class)::operator()() const"
+ "auto JSC::DFG::ByteCodeParser::handleIntrinsicCall(Node *, Operand, CallVariant, Intrinsic, int, int, BytecodeIndex, NodeType, InlineCallFrame::Kind, CodeSpecializationKind, SpeculatedType, const (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2348:39) &)::(anonymous class)::operator()(Node *) const"
+ "auto JSC::FTL::(anonymous namespace)::LowerDFGToB3::compileCallOrConstructVarargsSpread()::(anonymous class)::operator()(auto, Node *) const [self:auto = std::reference_wrapper<const WTF::RecursableLambda<(lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:14486:70)>>]"
+ "auto JSC::FTL::(anonymous namespace)::LowerDFGToB3::compileForwardVarargsWithSpread()::(anonymous class)::operator()(auto, Node *, LValue) const [self:auto = std::reference_wrapper<const WTF::RecursableLambda<(lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:15527:47)>>]"
+ "bool JSC::DFG::ByteCodeParser::handleIntrinsicGetter(Operand, SpeculatedType, const GetByVariant &, Node *, Node *, const ChecksFunctor &) [ChecksFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:7495:32)]"
+ "bool JSC::DFG::ByteCodeParser::handleRecursiveTailCall(Node *, CallVariant, int, int, const ChecksFunctor &) [ChecksFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2348:39)]"
+ "void JSC::DFG::ByteCodeParser::inlineCall(Node *, Operand, CallVariant, int, int, InlineCallFrame::Kind, BasicBlock *, const ChecksFunctor &) [ChecksFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2432:24)]"
+ "void JSC::DFG::ByteCodeParser::inlineCall(Node *, Operand, CallVariant, int, int, InlineCallFrame::Kind, BasicBlock *, const ChecksFunctor &) [ChecksFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2503:25)]"
+ "void JSC::DFG::clobberize(Graph &, Node *, const ReadFunctor &, const WriteFunctor &, const DefFunctor &, const ClobberTopFunctor &) [ReadFunctor = JSC::DFG::NoOpClobberize, WriteFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGArgumentsEliminationPhase.cpp:617:21), DefFunctor = JSC::DFG::NoOpClobberize, ClobberTopFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGClobberize.h:53:47)]"
+ "void JSC::DFG::clobberize(Graph &, Node *, const ReadFunctor &, const WriteFunctor &, const DefFunctor &, const ClobberTopFunctor &) [ReadFunctor = JSC::DFG::NoOpClobberize, WriteFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGArgumentsEliminationPhase.cpp:784:25), DefFunctor = JSC::DFG::NoOpClobberize, ClobberTopFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGClobberize.h:53:47)]"
+ "void JSC::DFG::clobberize(Graph &, Node *, const ReadFunctor &, const WriteFunctor &, const DefFunctor &, const ClobberTopFunctor &) [ReadFunctor = JSC::DFG::NoOpClobberize, WriteFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGClobbersExitState.cpp:126:13), DefFunctor = JSC::DFG::NoOpClobberize, ClobberTopFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGClobberize.h:53:47)]"
+ "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13904:13), DoubleFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13907:13)]"
+ "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13918:13), DoubleFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13921:13)]"
+ "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13932:13), DoubleFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13935:13)]"
+ "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13946:13), DoubleFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13949:13)]"
- "(\n) {\n"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/WebKitAdditions/JITCageAdditions.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/Assertions.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/Box.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/CheckedArithmetic.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/CheckedPtr.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/CheckedRef.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/ConcurrentPtrHashSet.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/Deque.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/Dominators.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/FastBitVector.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/HashTable.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/IndexMap.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/InlineMap.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/IntervalSet.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/LEBDecoder.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/LazyRef.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/LazyUniqueRef.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/LockAlgorithmInlines.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/Markable.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/NaturalLoops.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/RedBlackTree.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/RefCounted.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/RefPtr.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/RobinHoodHashTable.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/SequesteredAllocator.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/SequesteredImmortalHeap.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/SinglyLinkedListWithTail.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/StdLibExtras.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/ThreadSafeWeakHashSet.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/ThreadSafeWeakPtr.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/TypeCasts.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/Vector.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/WeakPtr.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/WeakRef.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/text/StringBuilder.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/text/StringCommon.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/text/StringConcatenate.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/wtf/text/StringImpl.h"
- "CallOptimizationResult JSC::DFG::ByteCodeParser::handleIntrinsicCall(Node *, Operand, CallVariant, Intrinsic, int, int, BytecodeIndex, NodeType, InlineCallFrame::Kind, CodeSpecializationKind, SpeculatedType, const ChecksFunctor &) [ChecksFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2344:39)]"
- "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22086:45), F2 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22092:42)]"
- "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22123:49), F2 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22126:46)]"
- "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22146:49), F2 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22149:46)]"
- "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22165:45), F2 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22169:42)]"
- "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22194:45), F2 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22198:42)]"
- "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22223:45), F2 = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22227:42)]"
- "auto JSC::DFG::ByteCodeParser::handleIntrinsicCall(Node *, Operand, CallVariant, Intrinsic, int, int, BytecodeIndex, NodeType, InlineCallFrame::Kind, CodeSpecializationKind, SpeculatedType, const (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2344:39) &)::(anonymous class)::operator()() const"
- "auto JSC::DFG::ByteCodeParser::handleIntrinsicCall(Node *, Operand, CallVariant, Intrinsic, int, int, BytecodeIndex, NodeType, InlineCallFrame::Kind, CodeSpecializationKind, SpeculatedType, const (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2344:39) &)::(anonymous class)::operator()(Node *) const"
- "auto JSC::FTL::(anonymous namespace)::LowerDFGToB3::compileCallOrConstructVarargsSpread()::(anonymous class)::operator()(auto, Node *) const [self:auto = std::reference_wrapper<const WTF::RecursableLambda<(lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:14474:70)>>]"
- "auto JSC::FTL::(anonymous namespace)::LowerDFGToB3::compileForwardVarargsWithSpread()::(anonymous class)::operator()(auto, Node *, LValue) const [self:auto = std::reference_wrapper<const WTF::RecursableLambda<(lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:15515:47)>>]"
- "bool JSC::DFG::ByteCodeParser::handleIntrinsicGetter(Operand, SpeculatedType, const GetByVariant &, Node *, Node *, const ChecksFunctor &) [ChecksFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:7416:32)]"
- "bool JSC::DFG::ByteCodeParser::handleRecursiveTailCall(Node *, CallVariant, int, int, const ChecksFunctor &) [ChecksFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2344:39)]"
- "void JSC::DFG::ByteCodeParser::inlineCall(Node *, Operand, CallVariant, int, int, InlineCallFrame::Kind, BasicBlock *, const ChecksFunctor &) [ChecksFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2428:24)]"
- "void JSC::DFG::ByteCodeParser::inlineCall(Node *, Operand, CallVariant, int, int, InlineCallFrame::Kind, BasicBlock *, const ChecksFunctor &) [ChecksFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2499:25)]"
- "void JSC::DFG::clobberize(Graph &, Node *, const ReadFunctor &, const WriteFunctor &, const DefFunctor &, const ClobberTopFunctor &) [ReadFunctor = JSC::DFG::NoOpClobberize, WriteFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGArgumentsEliminationPhase.cpp:556:21), DefFunctor = JSC::DFG::NoOpClobberize, ClobberTopFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGClobberize.h:53:47)]"
- "void JSC::DFG::clobberize(Graph &, Node *, const ReadFunctor &, const WriteFunctor &, const DefFunctor &, const ClobberTopFunctor &) [ReadFunctor = JSC::DFG::NoOpClobberize, WriteFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGArgumentsEliminationPhase.cpp:723:25), DefFunctor = JSC::DFG::NoOpClobberize, ClobberTopFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGClobberize.h:53:47)]"
- "void JSC::DFG::clobberize(Graph &, Node *, const ReadFunctor &, const WriteFunctor &, const DefFunctor &, const ClobberTopFunctor &) [ReadFunctor = JSC::DFG::NoOpClobberize, WriteFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGClobbersExitState.cpp:118:13), DefFunctor = JSC::DFG::NoOpClobberize, ClobberTopFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/dfg/DFGClobberize.h:53:47)]"
- "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13892:13), DoubleFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13895:13)]"
- "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13906:13), DoubleFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13909:13)]"
- "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13920:13), DoubleFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13923:13)]"
- "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13934:13), DoubleFunctor = (lambda at /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/JavaScriptCore/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13937:13)]"
```
