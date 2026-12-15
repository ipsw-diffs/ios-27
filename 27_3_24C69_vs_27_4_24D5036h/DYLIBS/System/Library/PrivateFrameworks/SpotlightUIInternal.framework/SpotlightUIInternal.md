## SpotlightUIInternal

> `/System/Library/PrivateFrameworks/SpotlightUIInternal.framework/SpotlightUIInternal`

```diff

-250.3.3.0.0
-  __TEXT.__text: 0x52628
-  __TEXT.__objc_methlist: 0x5cc8
+250.4.1.0.0
+  __TEXT.__text: 0x52460
+  __TEXT.__objc_methlist: 0x5cd0
   __TEXT.__const: 0x14b8
   __TEXT.__cstring: 0x146a
-  __TEXT.__oslogstring: 0x14b6
+  __TEXT.__oslogstring: 0x14f6
   __TEXT.__gcc_except_tab: 0x2dc
   __TEXT.__ustring: 0x4
   __TEXT.__dlopen_cstrs: 0x54

   __AUTH_CONST.__objc_doubleobj: 0x60
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_arrayobj: 0x60
-  __AUTH_CONST.__auth_got: 0xe60
+  __AUTH_CONST.__auth_got: 0xe48
   __AUTH.__objc_data: 0x948
   __AUTH.__data: 0x2e8
   __DATA.__objc_ivar: 0x408

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 2101
-  Symbols:   3260
+  Functions: 2102
+  Symbols:   3258
   CStrings:  373
 
Symbols:
+ -[SPUISearchViewController didFinishPerformingCommand:]
+ GCC_except_table95
- GCC_except_table94
- _SPLogForSPLogCategoryTelemetry
- _kdebug_trace
- _os_signpost_id_generate
Functions:
~ -[SPUISearchModel didReceiveResponse:] : 184 -> 212
~ -[SPUIResultsViewController searchAgentUpdatedResults:] : 2336 -> 2072
~ -[SPUIResultsViewController _pushSectionsUpdate] : 1516 -> 1632
~ ___59-[SPUISearchViewController searchViewDidPresentFromSource:]_block_invoke : 272 -> 80
~ -[SPUISearchHeader beginDictation] : 380 -> 280
~ ___34-[SPUISearchHeader beginDictation]_block_invoke : 376 -> 316
~ -[SPUISearchHeader focusSearchFieldAndBeginDictation:selectAll:withReason:] : 696 -> 688
~ -[SPUISearchHeader queryContextDidChange:fromPreviousQueryId:allowZKW:] : 712 -> 588
~ -[SPUITextField textDidChange] : 64 -> 172
~ -[SPUITextView textViewDidChange:] : 132 -> 224
~ ___49-[SPUISearchModelGeneral updateWithQueryContext:]_block_invoke : 332 -> 444
~ -[SPUISearchModelZKW updateWithQueryContext:] : 508 -> 608
+ -[SPUISearchViewController didFinishPerformingCommand:]
~ -[SPUISearchViewController searchViewWillPresentFromSource:isOverApp:] : 4608 -> 4496
~ -[SPUISearchViewController searchViewDidPresentFromSource:] : 712 -> 608
~ -[SPUISearchViewController searchViewWillDismissWithReason:] : 624 -> 524
~ -[SPUISearchViewController searchViewDidDismissWithReason:] : 828 -> 724
CStrings:
+ "becoming first responder"
+ "beginning result rendering"
+ "did dismiss"
+ "did perform command"
+ "did present"
+ "received new results"
+ "starting query"
+ "starting zero keyword query"
+ "text changed"
+ "will dismiss"
+ "will present"
- "Got response %@"
- "bringUp"
- "bringUp end"
- "bringUp start"
- "dismiss"
- "dismiss end"
- "dismiss start"
- "finalPrewarm"
- "firstResponder"
- "keystroke"
- "tableUpdate"
```
