## BackBoardHIDEventFoundation

> `/System/Library/PrivateFrameworks/BackBoardHIDEventFoundation.framework/BackBoardHIDEventFoundation`

```diff

 877.3.10.0.0
-  __TEXT.__text: 0x3df18
+  __TEXT.__text: 0x3e6f4
   __TEXT.__objc_methlist: 0x22f8
   __TEXT.__const: 0x684
   __TEXT.__constg_swiftt: 0x1b0

   __TEXT.__swift5_reflstr: 0x12c
   __TEXT.__swift5_fieldmd: 0x1b0
   __TEXT.__swift5_builtin: 0x28
-  __TEXT.__cstring: 0x3473
+  __TEXT.__cstring: 0x3496
   __TEXT.__swift5_types: 0x24
   __TEXT.__swift5_proto: 0x24
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_assocty: 0x18
-  __TEXT.__gcc_except_tab: 0x48c
-  __TEXT.__oslogstring: 0x34a8
-  __TEXT.__unwind_info: 0xc48
+  __TEXT.__gcc_except_tab: 0x484
+  __TEXT.__oslogstring: 0x356d
+  __TEXT.__unwind_info: 0xc50
   __TEXT.__eh_frame: 0x158
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x1620
+  __DATA_CONST.__const: 0x1640
   __DATA_CONST.__objc_classlist: 0x1b8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x108

   __DATA_CONST.__objc_superrefs: 0x118
   __DATA_CONST.__objc_arraydata: 0x290
   __DATA_CONST.__got: 0x408
-  __AUTH_CONST.__const: 0xb58
+  __AUTH_CONST.__const: 0xb38
   __AUTH_CONST.__cfstring: 0x2b80
   __AUTH_CONST.__objc_const: 0x6100
   __AUTH_CONST.__objc_intobj: 0x3d8

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1096
-  Symbols:   2434
-  CStrings:  696
+  Functions: 1099
+  Symbols:   2437
+  CStrings:  699
 
Symbols:
+ -[BKEventDeferringEnvironmentGraph _constraintSourcePIDsForPredicateTarget:]
+ -[BKEventDeferringEnvironmentGraph _constraintsForPredicateTarget:selectionPath:]
+ GCC_except_table243
+ GCC_except_table283
+ GCC_except_table338
+ GCC_except_table396
+ GCC_except_table409
+ GCC_except_table412
+ GCC_except_table418
+ GCC_except_table421
+ GCC_except_table666
+ GCC_except_table669
+ GCC_except_table704
+ GCC_except_table753
+ GCC_except_table815
+ GCC_except_table831
+ GCC_except_table865
+ ___block_descriptor_36_e34_B16?0"BKSHIDEventDeferringRule"8l
+ ___block_descriptor_36_e47_B16?0"BKSHIDEventDeferringModalityAssertion"8l
- GCC_except_table242
- GCC_except_table282
- GCC_except_table337
- GCC_except_table395
- GCC_except_table408
- GCC_except_table411
- GCC_except_table417
- GCC_except_table420
- GCC_except_table665
- GCC_except_table668
- GCC_except_table703
- GCC_except_table752
- GCC_except_table814
- GCC_except_table830
- GCC_except_table862
- ___block_descriptor_32_e47_B16?0"BKSHIDEventDeferringModalityAssertion"8l
Functions:
~ ___70-[BKHIDEventDeliveryManager _lock_setDeferringRules:forClientWithPID:]_block_invoke : 632 -> 228
~ -[BKHIDEventDeliveryManager _lock_setDeferringRules:forClientWithPID:] : 208 -> 308
~ -[BKEventDeferringRuleNode sourceTarget] : 172 -> 148
~ -[BKEventDeferringEnvironmentGraph deferringPathForPID:dispatchTarget:returnModalities:returnConstraints:] : 1280 -> 1284
~ -[BKEventDeferringEnvironmentGraph _choosePredicateNodeFromSet:forSelectionPath:] : 1084 -> 1100
~ -[BKHIDEventDeliveryManager _deferringTargetsForChainPath:] : 612 -> 588
~ ___68-[BKHIDEventDeliveryManager setModalityAssertions:forClientWithPID:]_block_invoke : 524 -> 696
~ -[BKHIDEventDeliveryManager setModalityAssertions:forClientWithPID:] : 192 -> 244
+ ___70-[BKHIDEventDeliveryManager _lock_setDeferringRules:forClientWithPID:]_block_invoke.351
~ ___66-[BKEventDeferringGraph requestSelectionChanges:forClientWithPID:]_block_invoke : 3452 -> 3392
~ ___94-[BKEventDeferringEnvironmentGraph _applyConstraintDrivenSelectionForPID:previousConstraints:]_block_invoke.131 : 4204 -> 4212
~ -[BKEventDeferringEnvironmentGraph _latestConstrainedSiblingTargetForTarget:siblingTargets:siblingNodes:predicateTargets:selectionPath:] : 864 -> 1416
~ ___78-[BKEventDeferringEnvironmentGraph _revalidateSelectionAfterRuleChangeForPID:]_block_invoke_2 : 1584 -> 1608
~ -[BKEventDeferringEnvironmentGraph _nodeIsReachableFromSupernode:selectionPath:] : 1588 -> 1580
+ -[BKEventDeferringEnvironmentGraph _constraintsForPredicateTarget:selectionPath:]
~ -[BKEventDeferringEnvironmentGraph _derivedPathForTreeContainingNode:selectionPath:] : 352 -> 356
+ -[BKEventDeferringEnvironmentGraph _constraintSourcePIDsForPredicateTarget:]
CStrings:
+ "B16@?0@\"BKSHIDEventDeferringRule\"8"
+ "constraint %{public}@ ignored: not from pids %{public}@"
+ "latestConstrainedSiblingTargetForTarget: ignoring constraint %{public}@ on %{public}@: not from pids %{public}@"
+ "latestConstrainedSiblingTargetForTarget:%{public}@ (filtered) returning %{public}@"
+ "setDeferringRules: dropping rule with identity pid:%d from pid:%d: %{public}@"
+ "setModalityAssertions: target not owned by submitting pid(%d): %{public}@"
- "  sibling=%{public}@ constraints=%{public}@"
- "latestConstrainedSiblingTargetForTarget: returning %{public}@"
- "latestConstrainedSiblingTargetForTarget: targetTarget=%{public}@ siblings=%{public}@ map=%{public}@"
```
