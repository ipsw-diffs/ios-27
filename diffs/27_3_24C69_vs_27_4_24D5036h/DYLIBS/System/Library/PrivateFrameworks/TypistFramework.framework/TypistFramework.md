## TypistFramework

> `/System/Library/PrivateFrameworks/TypistFramework.framework/TypistFramework`

```diff

-508.1.0.0.0
-  __TEXT.__text: 0x57124
-  __TEXT.__objc_methlist: 0x444c
-  __TEXT.__const: 0x602
-  __TEXT.__ustring: 0x14bc
-  __TEXT.__cstring: 0x7122
-  __TEXT.__gcc_except_tab: 0xf88
+509.2.0.0.0
+  __TEXT.__text: 0x647f4
+  __TEXT.__objc_methlist: 0x5014
+  __TEXT.__const: 0x662
+  __TEXT.__ustring: 0x145a
+  __TEXT.__cstring: 0x85b2
+  __TEXT.__gcc_except_tab: 0x138c
   __TEXT.__dlopen_cstrs: 0x6d
   __TEXT.__oslogstring: 0xc
   __TEXT.__swift5_typeref: 0xaa

   __TEXT.__swift5_fieldmd: 0x94
   __TEXT.__swift5_proto: 0x4
   __TEXT.__swift5_types: 0x10
-  __TEXT.__unwind_info: 0x1160
+  __TEXT.__unwind_info: 0x1508
   __TEXT.__eh_frame: 0x48
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0xc28
-  __DATA_CONST.__objc_classlist: 0x1a8
+  __DATA_CONST.__const: 0x13c8
+  __DATA_CONST.__objc_classlist: 0x1f0
   __DATA_CONST.__objc_catlist: 0x38
-  __DATA_CONST.__objc_protolist: 0x20
+  __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2ef8
-  __DATA_CONST.__objc_superrefs: 0x138
-  __DATA_CONST.__objc_arraydata: 0x3cd0
-  __DATA_CONST.__got: 0x5b8
-  __AUTH_CONST.__const: 0x888
-  __AUTH_CONST.__cfstring: 0x12e00
-  __AUTH_CONST.__objc_const: 0x57b0
-  __AUTH_CONST.__objc_intobj: 0xbd0
-  __AUTH_CONST.__objc_arrayobj: 0x3f0
-  __AUTH_CONST.__objc_dictobj: 0x3e8
+  __DATA_CONST.__objc_selrefs: 0x3788
+  __DATA_CONST.__objc_superrefs: 0x170
+  __DATA_CONST.__objc_arraydata: 0x3bf8
+  __DATA_CONST.__got: 0x670
+  __AUTH_CONST.__const: 0x908
+  __AUTH_CONST.__cfstring: 0x14000
+  __AUTH_CONST.__objc_const: 0x6a10
+  __AUTH_CONST.__objc_intobj: 0x960
+  __AUTH_CONST.__objc_arrayobj: 0x480
+  __AUTH_CONST.__objc_dictobj: 0x460
   __AUTH_CONST.__objc_doubleobj: 0xe0
   __AUTH_CONST.__objc_floatobj: 0x20
-  __AUTH_CONST.__auth_got: 0x7a0
-  __AUTH.__objc_data: 0xef8
+  __AUTH_CONST.__auth_got: 0x878
+  __AUTH.__objc_data: 0x11c8
   __AUTH.__data: 0x28
-  __DATA.__objc_ivar: 0x394
-  __DATA.__data: 0x200
-  __DATA.__bss: 0x3f0
+  __DATA.__objc_ivar: 0x450
+  __DATA.__data: 0x2c8
+  __DATA.__bss: 0x400
   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x1b8
-  __DATA_DIRTY.__bss: 0x48
+  __DATA_DIRTY.__bss: 0x20
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/CoreGraphics
+  - /System/Library/Frameworks/CoreText.framework/CoreText
   - /System/Library/Frameworks/Foundation.framework/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/Frameworks/NaturalLanguage.framework/NaturalLanguage
   - /System/Library/Frameworks/PencilKit.framework/PencilKit
   - /System/Library/Frameworks/QuartzCore.framework/QuartzCore
+  - /System/Library/Frameworks/Security.framework/Security
   - /System/Library/Frameworks/UIKit.framework/UIKit
   - /System/Library/PrivateFrameworks/AccessibilityUtilities.framework/AccessibilityUtilities
   - /System/Library/PrivateFrameworks/AssistantServices.framework/AssistantServices
+  - /System/Library/PrivateFrameworks/BackBoardServices.framework/BackBoardServices
   - /System/Library/PrivateFrameworks/BaseBoard.framework/BaseBoard
   - /System/Library/PrivateFrameworks/FrontBoardServices.framework/FrontBoardServices
   - /System/Library/PrivateFrameworks/GraphicsServices.framework/GraphicsServices

   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  Functions: 1643
-  Symbols:   2791
-  CStrings:  2477
+  Functions: 1920
+  Symbols:   3329
+  CStrings:  2631
 
Symbols:
+ +[TYHardwareKeyboardAttachment servicePropertiesForDescription:]
+ +[TYHardwareKeyboardDescription defaultPhysicalTypeForRegion:]
+ +[TYHardwareKeyboardDescription descriptionForCurrentInputMode]
+ +[TYHardwareKeyboardDescription descriptionForLegacyLanguage:]
+ +[TYHardwareKeyboardDescription descriptionWithInputModeIdentifier:]
+ +[TYHardwareKeyboardDescription descriptionWithRegion:]
+ +[TYHardwareKeyboardDescription descriptionWithRegion:layout:]
+ +[TYHardwareKeyboardDescription descriptionWithRegion:physicalType:layout:]
+ +[TYHardwareKeyboardDescription descriptionWithRegionName:]
+ +[TYHardwareKeyboardDescription knownRegions]
+ +[TYHardwareKeyboardDescription legacyLanguageForCountryCode:]
+ +[TYHardwareKeyboardDescription legacyLanguageToLayoutName]
+ +[TYHardwareKeyboardDescription legacyLayoutNameToLanguage]
+ +[TYKeyTranslator collectSequencesForLayout:physicalType:into:error:]
+ +[TYKeyTranslator layoutIndependentKeys]
+ +[TYKeyTranslator modifierKeys]
+ +[TYKeyTranslator translatorForLayout:physicalType:error:]
+ +[TYKeyboardLayoutChange activeEntryIn:]
+ +[TYKeyboardLayoutChange activeInputModeIdentifier]
+ +[TYKeyboardLayoutChange appleKeyboards]
+ +[TYKeyboardLayoutChange applyLayout:error:]
+ +[TYKeyboardLayoutChange checkLayout:error:]
+ +[TYKeyboardLayoutChange entryForLayout:error:]
+ +[TYKeyboardLayoutChange entryMatching:in:]
+ +[TYKeyboardLayoutChange layoutInEffectForRegion:]
+ +[TYKeyboardLayoutChange replaceEntry:with:]
+ +[TYKeyboardLayoutChange restoreStrandedChanges]
+ +[TYKeyboardLayoutChange waitForInputModeControllerToReach:]
+ +[TYVirtualKeyboardService anyKeyboardAttached]
+ +[TYVirtualKeyboardService processCanPublishServices]
+ +[TYVirtualKeyboardService publishedIdentifiers]
+ +[TypistDevanagariSyllable conjunctLigatureAtIndex:inGrapheme:]
+ +[TypistDevanagariSyllable conjunctLigatureTypeForFirstConsonant:secondConsonant:]
+ +[TypistDevanagariSyllable frameConsonantKeyForConjunctLigature:]
+ +[TypistDevanagariSyllable isLongIIMatra:]
+ +[TypistHWKeyboard anyHardwareKeyboardAttached]
+ +[TypistKeyboard _isTouchAction:]
+ +[TypistKeyboard appearanceOfKeyboardBackground:]
+ +[TypistKeyboard isGlobeKey:]
+ +[TypistKeyboard keyPlanesMovingKeyRender:into:]
+ +[TypistKeyboard keyPlanesResolvingGlobeKey:]
+ +[TypistKeyboard renderInfoForKeyboardLayout:keyRender:]
+ +[TypistKeyboardData clearCachedPredictivePrefSetting]
+ +[TypistKeyboardData getCachedPredictivePrefSetting]
+ +[TypistKeyboardDataInProcess dockItemButtonForKey:inDockView:]
+ +[TypistKeyboardDataInProcess dockItemButtonForKey:layout:]
+ +[TypistKeyboardDataInProcess dockViewForLayout:]
+ +[TypistKeyboardDataInProcess entryNameForDockItemButton:identifier:layout:inPlane:]
+ +[TypistKeyboardDataInProcess fieldsForDisplayContents:]
+ +[TypistKeyboardDataInProcess fieldsForDockItem:slot:layout:defaultPlane:]
+ +[TypistKeyboardDataInProcess fixedSpaceRectForLayoutRect:]
+ +[TypistKeyboardDataInProcess fontFieldsForTextStyle:]
+ +[TypistKeyboardDataInProcess keyRenderForKey:traits:factory:]
+ +[TypistKeyboardDataInProcess keyboardDockForLayout:defaultPlane:]
+ +[TypistKeyboardDataInProcess languageIndicatorForKeyboard:layout:]
+ +[TypistKeyboardDataInProcess materialOfBackdropView:emptyBackground:]
+ +[TypistKeyboardDataInProcess renderBlocksForKeyboard:layout:defaultPlane:]
+ +[TypistKeyboardDataInProcess renderFieldsForKey:factory:plane:layout:drawnInDock:readsKeyRender:]
+ +[TypistKeyboardDataInProcess renderFieldsForKey:traits:factory:layout:readsKeyRender:]
+ +[TypistKeyboardDataInProcess splitFramesOfInputBackdrop:]
+ +[TypistKeyboardDataInProcess tapPointOfDockItemButton:]
+ +[TypistKeyboardDataInProcess tapRegionOfDockItemButton:]
+ +[TypistKeyboardDataInputUIClient canReportDrawingOfVisibleKeyplane]
+ +[TypistKeyboardDataInputUIClient getDrawingOfVisibleKeyplane]
+ +[TypistKeyboardUtilities kbdPid]
+ +[TypistKeyboardUtilities textFromReader:matching:pollInterval:timeout:matched:]
+ +[TypistKeyboardUtilities waitForKbdOtherThanPid:timeout:]
+ +[TypistKeyboardUtilities(KeyboardUI) keyboardToScreenTransformForOrientation:]
+ +[TypistKeyboardUtilities(KeyboardUI) restartKbdAndRefocusTextInput:andWaitForKeyboardID:]
+ +[TypistKeyboardUtilities(MathUtilities) actAimForKey:]
+ +[TypistKeyboardUtilities(MathUtilities) actKeyStringForKey:]
+ +[TypistKeyboardUtilities(MathUtilities) applyACTErrorFromGenerator:toPoint:key:rect:keyboardToScreen:]
+ +[TypistKeyboardUtilities(MathUtilities) applyACTErrorFromGenerator:toPoint:key:rect:scale:keyboardToScreen:]
+ +[TypistKeyboardUtilities(MathUtilities) generateGaussianPointWithMean:andSigma:carry:]
+ +[TypistKeyboardUtilities(MathUtilities) generateThumbArcPointForKeyCenter:reference:errorScale:overextensionRate:crampingRate:millimetresPerPoint:carry:]
+ +[TypistKeyboardUtilities(MathUtilities) generateThumbReachPointForKeyCenter:reference:errorScale:millimetresPerPoint:carry:]
+ +[TypistKeyboardUtilities(MathUtilities) generateTwoThumbArcPointForKeyCenter:leftReference:rightReference:errorScale:overextensionRate:crampingRate:millimetresPerPoint:carry:]
+ +[TypistKeyboardUtilities(MathUtilities) generateUniformPointWithMean:andBounds:carry:]
+ +[TypistKeyboardUtilities(MathUtilities) keyPitchOfPoints:]
+ +[TypistKeyboardUtilities(MathUtilities) paddedFrameForKey:]
+ +[TypistKeyboardUtilities(MathUtilities) validatedMT19937Seed:]
+ +[TypistPathUtilities(Devanagari) _appendAnchorAlignedStrokesFrom:targetAnchorX:toStrokes:]
+ +[TypistPathUtilities(Devanagari) _appendBezierSegments:startIndex:endIndex:offset:subdivideCurves:toPath:]
+ +[TypistPathUtilities(Devanagari) _appendFinalConsonantOrLigatureForType:finalChar:finalData:finalConsonantOffsetX:hasPrecedingHalfConsonant:hasRakar:withPathMap:extraAdvanceX:toStrokes:]
+ +[TypistPathUtilities(Devanagari) _appendHalfFormForConsonant:withData:nextConsonant:nextData:atOffsetX:withPathMap:toStrokes:]
+ +[TypistPathUtilities(Devanagari) _appendHeadlineSegmentFromX:toX:atY:toStrokes:]
+ +[TypistPathUtilities(Devanagari) _appendMarksInGrapheme:fromIndex:withPathMap:finalConsonant:finalBodyBounds:hasSubjoinedStack:hasRakar:effectiveStemX:currentAdvance:rightMatraStemX:toStrokes:]
+ +[TypistPathUtilities(Devanagari) _appendNonFinalHalfFormsInGrapheme:consonantIndices:finalChar:finalData:startOffsetX:withPathMap:headlineStartX:foundHeadlineStart:toStrokes:]
+ +[TypistPathUtilities(Devanagari) _appendNonFinalLigatureHalfFormForType:afterLigChar:afterLigData:atOffsetX:hasPrecedingHalfConsonant:withPathMap:headlineStartX:foundHeadlineStart:toStrokes:]
+ +[TypistPathUtilities(Devanagari) _appendRakarStrokesForConsonant:withBodyStrokes:halantData:effectiveStemX:toStrokes:]
+ +[TypistPathUtilities(Devanagari) _appendReversedBezierSegments:fromIndex:downToIndex:subdivideCurves:toPath:]
+ +[TypistPathUtilities(Devanagari) _appendRightMatraForCharacter:withMarkData:effectiveStemX:currentAdvance:bodyMaxX:rightMatraStemX:toStrokes:]
+ +[TypistPathUtilities(Devanagari) _appendStrokes:withTransform:toStrokes:]
+ +[TypistPathUtilities(Devanagari) _appendSubdividedCubicCurveFrom:controlPoint1:controlPoint2:toPoint:intoPath:]
+ +[TypistPathUtilities(Devanagari) _appendSyllableHeadlineIfNeededForFirstChar:firstData:hasLeftMatra:clusterHeadlineStartX:currentAdvance:toStrokes:]
+ +[TypistPathUtilities(Devanagari) _appendTraRakarSlashFromHalantData:stemBounds:anchorX:joinPt:intoWedge:]
+ +[TypistPathUtilities(Devanagari) _bezierPathFromSegments:startIndex:endIndex:]
+ +[TypistPathUtilities(Devanagari) _combinedBoundsOfStrokes:]
+ +[TypistPathUtilities(Devanagari) _effectiveAnchorXForPathData:]
+ +[TypistPathUtilities(Devanagari) _effectiveConsonantIndicesInGrapheme:hasReph:trailingLigature:hasRakar:markStartIndex:]
+ +[TypistPathUtilities(Devanagari) _extractBodyStrokesFrom:forCharacter:withTransform:]
+ +[TypistPathUtilities(Devanagari) _extractCenterStemHalfFormStrokesFrom:withTransform:bridgeEndX:]
+ +[TypistPathUtilities(Devanagari) _extractKhariPaiHalfFormStrokesFrom:withTransform:]
+ +[TypistPathUtilities(Devanagari) _extractShraRibbonStrokeFrom:]
+ +[TypistPathUtilities(Devanagari) _extractStemStrokeFrom:]
+ +[TypistPathUtilities(Devanagari) _extractTraProngStrokeFrom:keepVerticalLeg:halantData:]
+ +[TypistPathUtilities(Devanagari) _extractTraVerticalLegProngFromSegments:count:anchorX:]
+ +[TypistPathUtilities(Devanagari) _graphemeHasLeadingOpenTopBreak:]
+ +[TypistPathUtilities(Devanagari) _headlineStartXForCharacter:withPathData:]
+ +[TypistPathUtilities(Devanagari) _headlineStartXForConjunctLigature:frameChar:frameData:]
+ +[TypistPathUtilities(Devanagari) _isVerticalRetroflexStackType:]
+ +[TypistPathUtilities(Devanagari) _lookupLeftMatraData:forLocale:]
+ +[TypistPathUtilities(Devanagari) _maxStrokeXInArray:]
+ +[TypistPathUtilities(Devanagari) _minBodyInkXForPathData:character:]
+ +[TypistPathUtilities(Devanagari) _prependLeftMatraStemIfNeededForGrapheme:withPathMap:forLocale:iMatraData:stemOriginX:toStrokes:]
+ +[TypistPathUtilities(Devanagari) _processDevanagariCharacter:withPathMap:forLocale:]
+ +[TypistPathUtilities(Devanagari) _reverseStroke:andAppendContinuousStroke:]
+ +[TypistPathUtilities(Devanagari) _reversedTraUpperProngFromSegments:count:anchorX:stemMidY:]
+ +[TypistPathUtilities(Devanagari) _segmentsFromBezierPath:]
+ +[TypistPathUtilities(Devanagari) _shiftDevanagariPath:forCharacters:]
+ +[TypistPathUtilities(Devanagari) _synthesizeConjunctLigatureStrokesForType:withPathMap:atOffsetX:hasPrecedingHalfConsonant:includeVerticalStem:extraAdvanceX:]
+ +[TypistPathUtilities(Devanagari) _synthesizeIrregularRaVowelForMark:withMarkData:raBodyBounds:effectiveStemX:]
+ +[TypistPathUtilities(Devanagari) _synthesizeJnaLigatureStrokesWithPathMap:atOffsetX:includeVerticalStem:]
+ +[TypistPathUtilities(Devanagari) _synthesizeKshaLigatureStrokesWithPathMap:atOffsetX:includeVerticalStem:extraAdvanceX:]
+ +[TypistPathUtilities(Devanagari) _synthesizeLeftMatraCanopy:stemOriginX:targetStemX:]
+ +[TypistPathUtilities(Devanagari) _synthesizeRephStrokeFromRaData:atAnchorX:]
+ +[TypistPathUtilities(Devanagari) _synthesizeShraLigatureStrokesWithPathMap:atOffsetX:includeVerticalStem:]
+ +[TypistPathUtilities(Devanagari) _synthesizeTraContinuousWedgeFromTaData:segments:count:anchorX:halantData:]
+ +[TypistPathUtilities(Devanagari) _synthesizeTraLigatureStrokesWithPathMap:atOffsetX:hasPrecedingHalfConsonant:includeVerticalStem:]
+ +[TypistPathUtilities(Devanagari) _synthesizeVerticalRetroflexStackForType:withPathMap:atOffsetX:]
+ +[TypistPathUtilities(Devanagari) _truncateStrokeAtMaxX:]
+ -[TYHardwareKeyboardAttachment .cxx_destruct]
+ -[TYHardwareKeyboardAttachment attach:]
+ -[TYHardwareKeyboardAttachment dealloc]
+ -[TYHardwareKeyboardAttachment deliver:completion:]
+ -[TYHardwareKeyboardAttachment deliveries]
+ -[TYHardwareKeyboardAttachment deliveryQueue]
+ -[TYHardwareKeyboardAttachment detach:]
+ -[TYHardwareKeyboardAttachment initWithDescription:]
+ -[TYHardwareKeyboardAttachment keyboardDescription]
+ -[TYHardwareKeyboardAttachment layoutChange]
+ -[TYHardwareKeyboardAttachment service]
+ -[TYHardwareKeyboardAttachment setLayoutChange:]
+ -[TYHardwareKeyboardAttachment waitForDeliveries]
+ -[TYHardwareKeyboardDescription .cxx_destruct]
+ -[TYHardwareKeyboardDescription copyWithZone:]
+ -[TYHardwareKeyboardDescription countryCode]
+ -[TYHardwareKeyboardDescription description]
+ -[TYHardwareKeyboardDescription hash]
+ -[TYHardwareKeyboardDescription initWithRegion:physicalType:layout:]
+ -[TYHardwareKeyboardDescription isEqual:]
+ -[TYHardwareKeyboardDescription keyboardLanguage]
+ -[TYHardwareKeyboardDescription layout]
+ -[TYHardwareKeyboardDescription legacyLanguage]
+ -[TYHardwareKeyboardDescription legacyLayoutName]
+ -[TYHardwareKeyboardDescription physicalType]
+ -[TYHardwareKeyboardDescription region]
+ -[TYHardwareKeyboardDescription setLayout:]
+ -[TYHardwareKeyboardDescription setPhysicalType:]
+ -[TYHardwareKeyboardDescription setRegion:]
+ -[TYKeyTranslator .cxx_destruct]
+ -[TYKeyTranslator deadKeySequenceForCharacter:]
+ -[TYKeyTranslator deadKeySequences]
+ -[TYKeyTranslator initWithLayout:physicalType:learned:]
+ -[TYKeyTranslator layout]
+ -[TYKeyTranslator sequenceForCharacter:]
+ -[TYKeyTranslator sequences]
+ -[TYKeyTranslator setDeadKeySequences:]
+ -[TYKeyTranslator setLayout:]
+ -[TYKeyTranslator setSequences:]
+ -[TYKeyboardLayoutChange .cxx_destruct]
+ -[TYKeyboardLayoutChange applied]
+ -[TYKeyboardLayoutChange enabledSource]
+ -[TYKeyboardLayoutChange init]
+ -[TYKeyboardLayoutChange isStillInEffect]
+ -[TYKeyboardLayoutChange original]
+ -[TYKeyboardLayoutChange ownerBootSession]
+ -[TYKeyboardLayoutChange ownerPID]
+ -[TYKeyboardLayoutChange ownerStartTime]
+ -[TYKeyboardLayoutChange restore:]
+ -[TYKeyboardLayoutChange restored]
+ -[TYKeyboardLayoutChange setApplied:]
+ -[TYKeyboardLayoutChange setEnabledSource:]
+ -[TYKeyboardLayoutChange setOriginal:]
+ -[TYKeyboardLayoutChange setOwnerBootSession:]
+ -[TYKeyboardLayoutChange setOwnerPID:]
+ -[TYKeyboardLayoutChange setOwnerStartTime:]
+ -[TYKeyboardLayoutChange setRestored:]
+ -[TYKeystroke .cxx_destruct]
+ -[TYKeystroke advance]
+ -[TYKeystroke down]
+ -[TYKeystroke key]
+ -[TYKeystroke setAdvance:]
+ -[TYKeystroke setDown:]
+ -[TYKeystroke setKey:]
+ -[TYKeystrokePlan .cxx_destruct]
+ -[TYKeystrokePlan chordDescription]
+ -[TYKeystrokePlan chords]
+ -[TYKeystrokePlan init]
+ -[TYKeystrokePlan key:down:advance:]
+ -[TYKeystrokePlan keystrokes]
+ -[TYKeystrokePlan setChords:]
+ -[TYKeystrokePlan setKeystrokes:]
+ -[TYKeystrokePlan setUntypeable:]
+ -[TYKeystrokePlan untypeable]
+ -[TYKeystrokePlan wait:]
+ -[TYSequenceCollector .cxx_destruct]
+ -[TYSequenceCollector costs]
+ -[TYSequenceCollector deadKeys]
+ -[TYSequenceCollector init]
+ -[TYSequenceCollector offer:forText:]
+ -[TYSequenceCollector offerDeadKey:forText:]
+ -[TYSequenceCollector order]
+ -[TYSequenceCollector sequences]
+ -[TYSequenceCollector setCosts:]
+ -[TYSequenceCollector setDeadKeys:]
+ -[TYSequenceCollector setOrder:]
+ -[TYSequenceCollector setSequences:]
+ -[TYUsagePair hash]
+ -[TYUsagePair isEqual:]
+ -[TYVirtualKeyboardService .cxx_destruct]
+ -[TYVirtualKeyboardService attachWithTimeout:error:]
+ -[TYVirtualKeyboardService cancelled]
+ -[TYVirtualKeyboardService copyEventMatching:forService:]
+ -[TYVirtualKeyboardService dealloc]
+ -[TYVirtualKeyboardService detachWithTimeout:error:]
+ -[TYVirtualKeyboardService dispatchKeyWithUsagePage:usage:down:]
+ -[TYVirtualKeyboardService dynamicProperties]
+ -[TYVirtualKeyboardService initWithProperties:]
+ -[TYVirtualKeyboardService isAttached]
+ -[TYVirtualKeyboardService notification:withProperty:forService:]
+ -[TYVirtualKeyboardService openedSemaphore]
+ -[TYVirtualKeyboardService opened]
+ -[TYVirtualKeyboardService properties]
+ -[TYVirtualKeyboardService propertyForKey:forService:]
+ -[TYVirtualKeyboardService serviceID]
+ -[TYVirtualKeyboardService serviceQueue]
+ -[TYVirtualKeyboardService service]
+ -[TYVirtualKeyboardService setCancelled:]
+ -[TYVirtualKeyboardService setDynamicProperties:]
+ -[TYVirtualKeyboardService setOpened:]
+ -[TYVirtualKeyboardService setOpenedSemaphore:]
+ -[TYVirtualKeyboardService setOutputEvent:forService:]
+ -[TYVirtualKeyboardService setProperty:forKey:forService:]
+ -[TYVirtualKeyboardService setService:]
+ -[TYVirtualKeyboardService setServiceID:]
+ -[TYVirtualKeyboardService setServiceQueue:]
+ -[TYVirtualKeyboardService tearDown]
+ -[TypistDrawnKey .cxx_destruct]
+ -[TypistDrawnKey displayString]
+ -[TypistDrawnKey drawnStrings]
+ -[TypistDrawnKey isDualString]
+ -[TypistDrawnKey name]
+ -[TypistDrawnKey secondaryDisplayStrings]
+ -[TypistDrawnKey setDisplayString:]
+ -[TypistDrawnKey setDrawnStrings:]
+ -[TypistDrawnKey setIsDualString:]
+ -[TypistDrawnKey setName:]
+ -[TypistDrawnKey setSecondaryDisplayStrings:]
+ -[TypistHWKeyboard attach:]
+ -[TypistHWKeyboard attachLegacy:]
+ -[TypistHWKeyboard attachment]
+ -[TypistHWKeyboard currentAttachment]
+ -[TypistHWKeyboard detach:]
+ -[TypistHWKeyboard initWithDescription:]
+ -[TypistHWKeyboard isAttached]
+ -[TypistHWKeyboard joinLegacyAttachment]
+ -[TypistHWKeyboard keyboardDescription]
+ -[TypistHWKeyboard legacy]
+ -[TypistHWKeyboard notAttachedError]
+ -[TypistHWKeyboard planForText:translator:]
+ -[TypistHWKeyboard playKeystrokesAndWait:]
+ -[TypistHWKeyboard setAttachment:]
+ -[TypistHWKeyboard setCurrentAttachment:]
+ -[TypistHWKeyboard setKeyboardDescription:]
+ -[TypistHWKeyboard setLegacy:]
+ -[TypistHWKeyboard translator:]
+ -[TypistHWKeyboard typeString:error:]
+ -[TypistHWKeyboard usagePairsForPlan:]
+ -[TypistKeyboard _actErrorAppliedActions:]
+ -[TypistKeyboard _actRectForAction:]
+ -[TypistKeyboard _applyACTErrorToTapAction:]
+ -[TypistKeyboard _finishTapNoiseCarryForCharacterActions:noisedTapIndex:]
+ -[TypistKeyboard _forgetTapNoiseCarry]
+ -[TypistKeyboard _letterKeyPitch]
+ -[TypistKeyboard _noteACTUncoveredTap:key:]
+ -[TypistKeyboard _resolveACTReferenceKeyPitch]
+ -[TypistKeyboard _resolvedACTErrorScale]
+ -[TypistKeyboard _tapNoiseCarryForAim:afterActions:]
+ -[TypistKeyboard _tapNoiseRepeatCorrelation]
+ -[TypistKeyboard actErrorGeneratorAttributes]
+ -[TypistKeyboard applyKeyboardLayout:]
+ -[TypistKeyboard attachHardwareKeyboardWithDescription:error:]
+ -[TypistKeyboard capturesRenderInfo]
+ -[TypistKeyboard initWithHardwareKeyboardDescription:error:]
+ -[TypistKeyboard renderInfo]
+ -[TypistKeyboard resetACTErrorGeneratorWithSeed:]
+ -[TypistKeyboard setActErrorGeneratorAttributes:]
+ -[TypistKeyboard setCapturesRenderInfo:]
+ -[TypistKeyboard setTapNoiseRepeatCorrelation:]
+ -[TypistKeyboard stopACTErrorGenerator]
+ -[TypistKeyboard tapNoiseRepeatCorrelation]
+ -[TypistKeyboard usesACTErrorGenerator]
+ -[TypistKeyboard(DiscreteKeyActions) holdKey:duration:completion:]
+ -[TypistKeyboard(DiscreteKeyActions) holdKey:duration:whileHeld:completion:]
+ -[TypistKeyplaneDrawing .cxx_destruct]
+ -[TypistKeyplaneDrawing asPropertyList]
+ -[TypistKeyplaneDrawing isAutoShifted]
+ -[TypistKeyplaneDrawing isShiftLocked]
+ -[TypistKeyplaneDrawing isShifted]
+ -[TypistKeyplaneDrawing keyplaneName]
+ -[TypistKeyplaneDrawing keys]
+ -[TypistKeyplaneDrawing setIsAutoShifted:]
+ -[TypistKeyplaneDrawing setIsShiftLocked:]
+ -[TypistKeyplaneDrawing setIsShifted:]
+ -[TypistKeyplaneDrawing setKeyplaneName:]
+ -[TypistKeyplaneDrawing setKeys:]
+ GCC_except_table10
+ GCC_except_table106
+ GCC_except_table110
+ GCC_except_table112
+ GCC_except_table12
+ GCC_except_table125
+ GCC_except_table132
+ GCC_except_table138
+ GCC_except_table140
+ GCC_except_table142
+ GCC_except_table144
+ GCC_except_table15
+ GCC_except_table150
+ GCC_except_table16
+ GCC_except_table21
+ GCC_except_table22
+ GCC_except_table23
+ GCC_except_table28
+ GCC_except_table3
+ GCC_except_table34
+ GCC_except_table36
+ GCC_except_table4
+ GCC_except_table40
+ GCC_except_table44
+ GCC_except_table46
+ GCC_except_table50
+ GCC_except_table54
+ GCC_except_table56
+ GCC_except_table58
+ GCC_except_table60
+ GCC_except_table62
+ GCC_except_table66
+ GCC_except_table68
+ GCC_except_table71
+ GCC_except_table76
+ GCC_except_table79
+ GCC_except_table81
+ GCC_except_table93
+ _CFBooleanGetTypeID
+ _CFBooleanGetValue
+ _CFGetTypeID
+ _CFPreferencesAppSynchronize
+ _CFPreferencesCopyAppValue
+ _CGAffineTransformInvert
+ _CGRectStandardize
+ _CTFontCopyPostScriptName
+ _CTFontGetSize
+ _GSKeyboardReset
+ _GSKeyboardTranslateKey
+ _GSKeyboardTranslateKeyWithModifiers
+ _IOHIDEventCreateKeyboardEvent
+ _IOHIDEventSetIntegerValue
+ _NSLocalizedDescriptionKey
+ _OBJC_CLASS_$_BKSHIDKeyboardService
+ _OBJC_CLASS_$_HIDVirtualEventService
+ _OBJC_CLASS_$_NSHashTable
+ _OBJC_CLASS_$_NSMutableOrderedSet
+ _OBJC_CLASS_$_NSUUID
+ _OBJC_CLASS_$_TUIKeyboardLayoutFactory
+ _OBJC_CLASS_$_TYHardwareKeyboardAttachment
+ _OBJC_CLASS_$_TYHardwareKeyboardDescription
+ _OBJC_CLASS_$_TYKeyTranslator
+ _OBJC_CLASS_$_TYKeyboardLayoutChange
+ _OBJC_CLASS_$_TYKeystroke
+ _OBJC_CLASS_$_TYKeystrokePlan
+ _OBJC_CLASS_$_TYSequenceCollector
+ _OBJC_CLASS_$_TYVirtualKeyboardService
+ _OBJC_CLASS_$_TypistDrawnKey
+ _OBJC_CLASS_$_TypistKeyplaneDrawing
+ _OBJC_CLASS_$_UIKBKeyView
+ _OBJC_CLASS_$_UIKBRenderFactory
+ _OBJC_CLASS_$_UIKBTextStyle
+ _OBJC_CLASS_$_UITraitCollection
+ _OBJC_IVAR_$_TYHardwareKeyboardAttachment._deliveries
+ _OBJC_IVAR_$_TYHardwareKeyboardAttachment._deliveryQueue
+ _OBJC_IVAR_$_TYHardwareKeyboardAttachment._keyboardDescription
+ _OBJC_IVAR_$_TYHardwareKeyboardAttachment._layoutChange
+ _OBJC_IVAR_$_TYHardwareKeyboardAttachment._service
+ _OBJC_IVAR_$_TYHardwareKeyboardDescription._layout
+ _OBJC_IVAR_$_TYHardwareKeyboardDescription._legacyLanguage
+ _OBJC_IVAR_$_TYHardwareKeyboardDescription._legacyLayoutName
+ _OBJC_IVAR_$_TYHardwareKeyboardDescription._physicalType
+ _OBJC_IVAR_$_TYHardwareKeyboardDescription._region
+ _OBJC_IVAR_$_TYKeyTranslator._deadKeySequences
+ _OBJC_IVAR_$_TYKeyTranslator._layout
+ _OBJC_IVAR_$_TYKeyTranslator._sequences
+ _OBJC_IVAR_$_TYKeyboardLayoutChange._applied
+ _OBJC_IVAR_$_TYKeyboardLayoutChange._enabledSource
+ _OBJC_IVAR_$_TYKeyboardLayoutChange._original
+ _OBJC_IVAR_$_TYKeyboardLayoutChange._ownerBootSession
+ _OBJC_IVAR_$_TYKeyboardLayoutChange._ownerPID
+ _OBJC_IVAR_$_TYKeyboardLayoutChange._ownerStartTime
+ _OBJC_IVAR_$_TYKeyboardLayoutChange._restored
+ _OBJC_IVAR_$_TYKeystroke._advance
+ _OBJC_IVAR_$_TYKeystroke._down
+ _OBJC_IVAR_$_TYKeystroke._key
+ _OBJC_IVAR_$_TYKeystrokePlan._chords
+ _OBJC_IVAR_$_TYKeystrokePlan._keystrokes
+ _OBJC_IVAR_$_TYKeystrokePlan._untypeable
+ _OBJC_IVAR_$_TYSequenceCollector._costs
+ _OBJC_IVAR_$_TYSequenceCollector._deadKeys
+ _OBJC_IVAR_$_TYSequenceCollector._order
+ _OBJC_IVAR_$_TYSequenceCollector._sequences
+ _OBJC_IVAR_$_TYVirtualKeyboardService._cancelled
+ _OBJC_IVAR_$_TYVirtualKeyboardService._dynamicProperties
+ _OBJC_IVAR_$_TYVirtualKeyboardService._opened
+ _OBJC_IVAR_$_TYVirtualKeyboardService._openedSemaphore
+ _OBJC_IVAR_$_TYVirtualKeyboardService._properties
+ _OBJC_IVAR_$_TYVirtualKeyboardService._service
+ _OBJC_IVAR_$_TYVirtualKeyboardService._serviceID
+ _OBJC_IVAR_$_TYVirtualKeyboardService._serviceQueue
+ _OBJC_IVAR_$_TypistDrawnKey._displayString
+ _OBJC_IVAR_$_TypistDrawnKey._drawnStrings
+ _OBJC_IVAR_$_TypistDrawnKey._isDualString
+ _OBJC_IVAR_$_TypistDrawnKey._name
+ _OBJC_IVAR_$_TypistDrawnKey._secondaryDisplayStrings
+ _OBJC_IVAR_$_TypistHWKeyboard._attachment
+ _OBJC_IVAR_$_TypistHWKeyboard._keyboardDescription
+ _OBJC_IVAR_$_TypistHWKeyboard._legacy
+ _OBJC_IVAR_$_TypistKeyboard._actErrorGenerator
+ _OBJC_IVAR_$_TypistKeyboard._actErrorGeneratorAttributes
+ _OBJC_IVAR_$_TypistKeyboard._actErrorScale
+ _OBJC_IVAR_$_TypistKeyboard._actKeyboardToScreen
+ _OBJC_IVAR_$_TypistKeyboard._actReferenceKeyPitch
+ _OBJC_IVAR_$_TypistKeyboard._actReferenceKeyboard
+ _OBJC_IVAR_$_TypistKeyboard._capturesRenderInfo
+ _OBJC_IVAR_$_TypistKeyboard._loggedACTRectFallback
+ _OBJC_IVAR_$_TypistKeyboard._loggedACTUncoveredTaps
+ _OBJC_IVAR_$_TypistKeyboard._renderInfo
+ _OBJC_IVAR_$_TypistKeyboard._tapNoiseCarry
+ _OBJC_IVAR_$_TypistKeyboard._tapNoiseCarryAim
+ _OBJC_IVAR_$_TypistKeyboard._tapNoiseRepeatCorrelation
+ _OBJC_IVAR_$_TypistKeyplaneDrawing._isAutoShifted
+ _OBJC_IVAR_$_TypistKeyplaneDrawing._isShiftLocked
+ _OBJC_IVAR_$_TypistKeyplaneDrawing._isShifted
+ _OBJC_IVAR_$_TypistKeyplaneDrawing._keyplaneName
+ _OBJC_IVAR_$_TypistKeyplaneDrawing._keys
+ _OBJC_METACLASS_$_TYHardwareKeyboardAttachment
+ _OBJC_METACLASS_$_TYHardwareKeyboardDescription
+ _OBJC_METACLASS_$_TYKeyTranslator
+ _OBJC_METACLASS_$_TYKeyboardLayoutChange
+ _OBJC_METACLASS_$_TYKeystroke
+ _OBJC_METACLASS_$_TYKeystrokePlan
+ _OBJC_METACLASS_$_TYSequenceCollector
+ _OBJC_METACLASS_$_TYVirtualKeyboardService
+ _OBJC_METACLASS_$_TypistDrawnKey
+ _OBJC_METACLASS_$_TypistKeyplaneDrawing
+ _SecTaskCopyValueForEntitlement
+ _SecTaskCreateFromSelf
+ _TIGetLanguageSupportForHardwareKeyboard
+ _TIInputModeGetComponentsFromIdentifier
+ _TIInputModeGetLanguage
+ _TIInputModeGetLanguageWithRegion
+ _TIInputModeGetNormalizedIdentifier
+ _TYBootSession
+ _TYCarriedStandardNormalPoint
+ _TYChord
+ _TYEntryApplyingHardwareLayout
+ _TYGSPressKey
+ _TYHardwareKeyboardErrorDomain
+ _TYHardwareLayoutComponent
+ _TYHasHardwareLayouts
+ _TYIsDynamicProperty.keys
+ _TYIsDynamicProperty.onceToken
+ _TYIsLetterKey
+ _TYIsTypeableText
+ _TYKeyboardError
+ _TYKeyboardLayoutNameABC
+ _TYKeyboardLayoutNameAutomatic
+ _TYKeyboardLayoutNameBritish
+ _TYKeyboardLayoutNameCurrent
+ _TYKeyboardLayoutNameDvorak
+ _TYKeyboardLayoutNameFrench
+ _TYKeyboardLayoutNameGerman
+ _TYKeyboardLayoutNameUS
+ _TYKeyboardRegionArabic
+ _TYKeyboardRegionBelgian
+ _TYKeyboardRegionBritish
+ _TYKeyboardRegionBulgarian
+ _TYKeyboardRegionCanadianFrench
+ _TYKeyboardRegionCroatian
+ _TYKeyboardRegionCroatianStandard
+ _TYKeyboardRegionCzech
+ _TYKeyboardRegionDanish
+ _TYKeyboardRegionDutch
+ _TYKeyboardRegionFrench
+ _TYKeyboardRegionGerman
+ _TYKeyboardRegionGreek
+ _TYKeyboardRegionHebrew
+ _TYKeyboardRegionHungarian
+ _TYKeyboardRegionIcelandic
+ _TYKeyboardRegionItalian
+ _TYKeyboardRegionJapanese
+ _TYKeyboardRegionKorean
+ _TYKeyboardRegionLatinAmerica
+ _TYKeyboardRegionNorwegian
+ _TYKeyboardRegionPersian
+ _TYKeyboardRegionPolish
+ _TYKeyboardRegionPortuguese
+ _TYKeyboardRegionRomanian
+ _TYKeyboardRegionRussian
+ _TYKeyboardRegionSimplifiedChinese
+ _TYKeyboardRegionSlovak
+ _TYKeyboardRegionSpanish
+ _TYKeyboardRegionSwedish
+ _TYKeyboardRegionSwiss
+ _TYKeyboardRegionTaiwan
+ _TYKeyboardRegionThai
+ _TYKeyboardRegionTurkish
+ _TYKeyboardRegionTurkishQ
+ _TYKeyboardRegionTurkishStandard
+ _TYKeyboardRegionUS
+ _TYKeyboardRegionUSInternational
+ _TYKeyboardRegionUkrainian
+ _TYKeyboardRegionUnknown
+ _TYKeyboardTable
+ _TYLayoutError
+ _TYLayoutWaitUntil
+ _TYLegacyAttachment
+ _TYLegacyAttachmentLock
+ _TYLegacyAttachmentLock.lock
+ _TYLegacyAttachmentLock.onceToken
+ _TYMedian
+ _TYPark
+ _TYParkedChanges
+ _TYParkingRecord
+ _TYPlaneModifiers
+ _TYProcessHasEventDispatchEntitlement.entitled
+ _TYProcessHasEventDispatchEntitlement.onceToken
+ _TYProcessStartTime
+ _TYPublishedServices
+ _TYPublishedServices.onceToken
+ _TYPublishedServices.published
+ _TYSameHardwareLayout
+ _TYServiceError
+ _TYStoreParkedChanges
+ _TYVirtualKeyboardIdentifierKey
+ _TYVirtualKeyboardTransport
+ _TYWaitUntil
+ _TypistFixedSpaceRectValue
+ _TypistRendererFontAttributesFunction.function
+ _TypistRendererFontAttributesFunction.once
+ _TypistStringsInArray
+ _UIAccessibilityDarkerSystemColorsEnabled
+ _UIAccessibilityIsReduceTransparencyEnabled
+ _UIApp
+ _UIKeyboardDictationDockItemIdentifier
+ _UIKeyboardGetHardwareLayoutFromInputMode
+ _UIKeyboardGetInputModeKBStarLayout
+ _UIKeyboardGlobeDockItemIdentifier
+ __OBJC_$_CLASS_METHODS_TYHardwareKeyboardAttachment
+ __OBJC_$_CLASS_METHODS_TYHardwareKeyboardDescription
+ __OBJC_$_CLASS_METHODS_TYKeyTranslator
+ __OBJC_$_CLASS_METHODS_TYKeyboardLayoutChange
+ __OBJC_$_CLASS_METHODS_TYVirtualKeyboardService
+ __OBJC_$_CLASS_METHODS_TypistPathUtilities(Devanagari|Hangul)
+ __OBJC_$_CLASS_PROP_LIST_TYHardwareKeyboardDescription
+ __OBJC_$_CLASS_PROP_LIST_TYVirtualKeyboardService
+ __OBJC_$_CLASS_PROP_LIST_TypistHWKeyboard
+ __OBJC_$_INSTANCE_METHODS_TYHardwareKeyboardAttachment
+ __OBJC_$_INSTANCE_METHODS_TYHardwareKeyboardDescription
+ __OBJC_$_INSTANCE_METHODS_TYKeyTranslator
+ __OBJC_$_INSTANCE_METHODS_TYKeyboardLayoutChange
+ __OBJC_$_INSTANCE_METHODS_TYKeystroke
+ __OBJC_$_INSTANCE_METHODS_TYKeystrokePlan
+ __OBJC_$_INSTANCE_METHODS_TYSequenceCollector
+ __OBJC_$_INSTANCE_METHODS_TYVirtualKeyboardService
+ __OBJC_$_INSTANCE_METHODS_TypistDrawnKey
+ __OBJC_$_INSTANCE_METHODS_TypistKeyplaneDrawing
+ __OBJC_$_INSTANCE_VARIABLES_TYHardwareKeyboardAttachment
+ __OBJC_$_INSTANCE_VARIABLES_TYHardwareKeyboardDescription
+ __OBJC_$_INSTANCE_VARIABLES_TYKeyTranslator
+ __OBJC_$_INSTANCE_VARIABLES_TYKeyboardLayoutChange
+ __OBJC_$_INSTANCE_VARIABLES_TYKeystroke
+ __OBJC_$_INSTANCE_VARIABLES_TYKeystrokePlan
+ __OBJC_$_INSTANCE_VARIABLES_TYSequenceCollector
+ __OBJC_$_INSTANCE_VARIABLES_TYVirtualKeyboardService
+ __OBJC_$_INSTANCE_VARIABLES_TypistDrawnKey
+ __OBJC_$_INSTANCE_VARIABLES_TypistKeyplaneDrawing
+ __OBJC_$_PROP_LIST_TYHardwareKeyboardAttachment
+ __OBJC_$_PROP_LIST_TYHardwareKeyboardDescription
+ __OBJC_$_PROP_LIST_TYKeyTranslator
+ __OBJC_$_PROP_LIST_TYKeyboardLayoutChange
+ __OBJC_$_PROP_LIST_TYKeystroke
+ __OBJC_$_PROP_LIST_TYKeystrokePlan
+ __OBJC_$_PROP_LIST_TYSequenceCollector
+ __OBJC_$_PROP_LIST_TYVirtualKeyboardService
+ __OBJC_$_PROP_LIST_TypistDrawnKey
+ __OBJC_$_PROP_LIST_TypistKeyplaneDrawing
+ __OBJC_$_PROTOCOL_CLASS_METHODS_OPT_TypistKeyboardDataProtocol
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_HIDVirtualEventServiceDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCopying
+ __OBJC_$_PROTOCOL_METHOD_TYPES_HIDVirtualEventServiceDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSCopying
+ __OBJC_$_PROTOCOL_REFS_HIDVirtualEventServiceDelegate
+ __OBJC_CLASS_PROTOCOLS_$_TYHardwareKeyboardDescription
+ __OBJC_CLASS_PROTOCOLS_$_TYVirtualKeyboardService
+ __OBJC_CLASS_RO_$_TYHardwareKeyboardAttachment
+ __OBJC_CLASS_RO_$_TYHardwareKeyboardDescription
+ __OBJC_CLASS_RO_$_TYKeyTranslator
+ __OBJC_CLASS_RO_$_TYKeyboardLayoutChange
+ __OBJC_CLASS_RO_$_TYKeystroke
+ __OBJC_CLASS_RO_$_TYKeystrokePlan
+ __OBJC_CLASS_RO_$_TYSequenceCollector
+ __OBJC_CLASS_RO_$_TYVirtualKeyboardService
+ __OBJC_CLASS_RO_$_TypistDrawnKey
+ __OBJC_CLASS_RO_$_TypistKeyplaneDrawing
+ __OBJC_LABEL_PROTOCOL_$_HIDVirtualEventServiceDelegate
+ __OBJC_LABEL_PROTOCOL_$_NSCopying
+ __OBJC_METACLASS_RO_$_TYHardwareKeyboardAttachment
+ __OBJC_METACLASS_RO_$_TYHardwareKeyboardDescription
+ __OBJC_METACLASS_RO_$_TYKeyTranslator
+ __OBJC_METACLASS_RO_$_TYKeyboardLayoutChange
+ __OBJC_METACLASS_RO_$_TYKeystroke
+ __OBJC_METACLASS_RO_$_TYKeystrokePlan
+ __OBJC_METACLASS_RO_$_TYSequenceCollector
+ __OBJC_METACLASS_RO_$_TYVirtualKeyboardService
+ __OBJC_METACLASS_RO_$_TypistDrawnKey
+ __OBJC_METACLASS_RO_$_TypistKeyplaneDrawing
+ __OBJC_PROTOCOL_$_HIDVirtualEventServiceDelegate
+ __OBJC_PROTOCOL_$_NSCopying
+ ___31+[TYKeyTranslator modifierKeys]_block_invoke
+ ___38-[TypistHWKeyboard usagePairsForPlan:]_block_invoke
+ ___40+[TYKeyTranslator layoutIndependentKeys]_block_invoke
+ ___40+[TYKeyTranslator layoutIndependentKeys]_block_invoke_2
+ ___42-[TypistHWKeyboard playKeystrokesAndWait:]_block_invoke
+ ___43-[TypistHWKeyboard planForText:translator:]_block_invoke
+ ___43-[TypistHWKeyboard planForText:translator:]_block_invoke_2
+ ___43-[TypistHWKeyboard planForText:translator:]_block_invoke_3
+ ___44+[TYKeyboardLayoutChange replaceEntry:with:]_block_invoke
+ ___45+[TypistKeyboard keyPlanesResolvingGlobeKey:]_block_invoke
+ ___48+[TypistKeyboard keyPlanesMovingKeyRender:into:]_block_invoke
+ ___48+[TypistKeyboard keyPlanesMovingKeyRender:into:]_block_invoke_2
+ ___49+[TypistKeyboard appearanceOfKeyboardBackground:]_block_invoke
+ ___49+[TypistKeyboardDataInProcess getKeyboardLayout:]_block_invoke_5
+ ___51-[TYHardwareKeyboardAttachment deliver:completion:]_block_invoke
+ ___52-[TYVirtualKeyboardService attachWithTimeout:error:]_block_invoke
+ ___52-[TYVirtualKeyboardService attachWithTimeout:error:]_block_invoke_2
+ ___52-[TYVirtualKeyboardService attachWithTimeout:error:]_block_invoke_3
+ ___52-[TYVirtualKeyboardService attachWithTimeout:error:]_block_invoke_4
+ ___52-[TYVirtualKeyboardService detachWithTimeout:error:]_block_invoke
+ ___58+[TYKeyTranslator translatorForLayout:physicalType:error:]_block_invoke
+ ___58+[TypistKeyboardDataInProcess splitFramesOfInputBackdrop:]_block_invoke
+ ___59+[TYHardwareKeyboardDescription legacyLanguageToLayoutName]_block_invoke
+ ___59+[TYHardwareKeyboardDescription legacyLayoutNameToLanguage]_block_invoke
+ ___59+[TYHardwareKeyboardDescription legacyLayoutNameToLanguage]_block_invoke_2
+ ___59+[TypistKeyboardDataInProcess fixedSpaceRectForLayoutRect:]_block_invoke
+ ___59+[TypistKeyboardUtilities(MathUtilities) keyPitchOfPoints:]_block_invoke
+ ___59+[TypistPathUtilities(Devanagari) _segmentsFromBezierPath:]_block_invoke
+ ___60+[TYKeyboardLayoutChange waitForInputModeControllerToReach:]_block_invoke
+ ___61+[TypistKeyboardUtilities(MathUtilities) actKeyStringForKey:]_block_invoke
+ ___62+[TYHardwareKeyboardDescription legacyLanguageForCountryCode:]_block_invoke
+ ___69+[TYKeyTranslator collectSequencesForLayout:physicalType:into:error:]_block_invoke
+ ___76-[TypistKeyboard(DiscreteKeyActions) holdKey:duration:whileHeld:completion:]_block_invoke
+ ___76-[TypistKeyboard(DiscreteKeyActions) holdKey:duration:whileHeld:completion:]_block_invoke_2
+ ___TYIsDynamicProperty_block_invoke
+ ___TYLegacyAttachmentLock_block_invoke
+ ___TYProcessHasEventDispatchEntitlement_block_invoke
+ ___TYPublishedServices_block_invoke
+ ___TypistRendererFontAttributesFunction_block_invoke
+ ___block_descriptor_32_e29_q24?0"NSValue"8"NSValue"16l
+ ___block_descriptor_40_e5_B8?0l
+ ___block_descriptor_40_e8_32r_e17_v16?0"NSError"8lr32l8
+ ___block_descriptor_40_e8_32s_e24_v24?0"NSString"8S16S20ls32l8
+ ___block_descriptor_40_e8_32s_e38_B24?0"TYUsagePair"8"NSDictionary"16ls32l8
+ ___block_descriptor_40_e8_32s_e5_B8?0ls32l8
+ ___block_descriptor_48_e8_32s40r_e8_v12?0B8lr40l8s32l8
+ ___block_descriptor_48_e8_32s40s_e34_v16?0"<RCPEventStreamComposer>"8ls32l8s40l8
+ ___block_descriptor_48_e8_32s_e39_v32?0"NSString"8"NSDictionary"16^B24ls32l8
+ ___block_descriptor_48_e8_32s_e5_B8?0ls32l8
+ ___block_descriptor_56_e8_32s40s_e39_v32?0"NSString"8"NSDictionary"16^B24ls32l8s40l8
+ ___block_descriptor_62_e8_32r40r_e5_v8?0lr32l8r40l8
+ ___block_descriptor_64_e8_32s40s48r_e39_v32?0"NSString"8"NSDictionary"16^B24ls32l8r48l8s40l8
+ ___block_descriptor_64_e8_32s40s48r_e5_v8?0ls32l8s40l8r48l8
+ ___block_descriptor_64_e8_32s40s48s56bs_e5_v8?0ls32l8s40l8s48l8s56l8
+ ___block_descriptor_64_e8_32s40s_e17_v16?0"NSArray"8ls32l8s40l8
+ ___block_descriptor_80_e8_32s40r_e5_v8?0lr40l8s32l8
+ ___block_descriptor_80_e8_32s40s48s56s64s72bs_e52_v56?0"NSString"8{_NSRange=QQ}16{_NSRange=QQ}32^B48ls32l8s40l8s48l8s56l8s64l8s72l8
+ ___block_descriptor_88_e8_32s40s48s56r64r72r_e5_v8?0lr56l8r64l8s32l8r72l8s40l8s48l8
+ ___block_descriptor_88_e8_32s40s48s56r64r72r_e5_v8?0ls32l8s40l8r56l8r64l8r72l8s48l8
+ ___error
+ __cachedPredictivePrefSetting
+ __keyboardSettingsChangedToken
+ _actKeyStringForKey:.actNames
+ _actKeyStringForKey:.onceToken
+ _collectSequencesForLayout:physicalType:into:error:.onceToken
+ _description.physicalTypeNames
+ _dispatch_get_global_queue
+ _dispatch_group_wait
+ _dladdr
+ _dlopen
+ _dlsym
+ _erfc
+ _getpid
+ _kCTFontAttributeName
+ _kDevanagariJaString
+ _kDevanagariKaString
+ _kDevanagariLongIIMatraString
+ _kDevanagariNyaString
+ _kDevanagariShaString
+ _kDevanagariSsaString
+ _kDevanagariTaString
+ _kDevanagariTtaString
+ _kDevanagariTthaString
+ _kill
+ _layoutIndependentKeys.keys
+ _layoutIndependentKeys.onceToken
+ _legacyLanguageForCountryCode:.map
+ _legacyLanguageForCountryCode:.onceToken
+ _legacyLanguageToLayoutName.map
+ _legacyLanguageToLayoutName.onceToken
+ _legacyLayoutNameToLanguage.map
+ _legacyLayoutNameToLanguage.onceToken
+ _mach_absolute_time
+ _mach_timebase_info
+ _mach_wait_until
+ _malloc_type_malloc
+ _modifierKeys.modifiers
+ _modifierKeys.onceToken
+ _notify_check
+ _notify_register_check
+ _objc_loadWeakRetained
+ _objc_retain_x6
+ _objc_storeWeak
+ _objc_sync_enter
+ _objc_sync_exit
+ _strncmp
+ _sysctl
+ _sysctlbyname
+ _translatorForLayout:physicalType:error:.cache
+ _translatorForLayout:physicalType:error:.onceToken
- +[TypistHWKeyboard _convertHIDKeyboardTypeToGSKeyboardType:]
- +[TypistHWKeyboard _convertKeyboardLanguageToHIDCountryCode:]
- +[TypistHWKeyboard _convertKeyboardLanguageToHIDKeyboardType:]
- +[TypistHWKeyboard_Deprecated GSEventMaskToKeyboardMask:]
- +[TypistHWKeyboard_Deprecated _convertCountryCodeToHIDKeyboardType:]
- +[TypistHWKeyboard_Deprecated _convertGSKeyboardTypeToIOHIDKeyboardType:]
- +[TypistHWKeyboard_Deprecated _convertHIDKeyboardTypeToGSKeyboardType:]
- +[TypistHWKeyboard_Deprecated _determineAppropriatePropertyDictionaryForHWModelStr:]
- +[TypistHWKeyboard_Deprecated _getModifierMaskMap]
- +[TypistHWKeyboard_Deprecated keyboardCountryCodes]
- +[TypistHWKeyboard_Deprecated modifierCharMap]
- +[TypistKeyboard typeStringOnHardwareKeyboard:withLanguage:]
- +[TypistPathUtilities _appendAnchorAlignedStrokesFrom:targetAnchorX:toStrokes:]
- +[TypistPathUtilities _appendHalfFormForConsonant:withData:nextConsonant:nextData:atOffsetX:withPathMap:toStrokes:]
- +[TypistPathUtilities _appendMarksInGrapheme:fromIndex:withPathMap:finalConsonant:raBodyBounds:hasRakar:effectiveStemX:currentAdvance:rightMatraStemX:toStrokes:]
- +[TypistPathUtilities _appendRakarStrokesForConsonant:withBodyStrokes:halantData:effectiveStemX:toStrokes:]
- +[TypistPathUtilities _combinedBoundsOfStrokes:]
- +[TypistPathUtilities _effectiveAnchorXForPathData:]
- +[TypistPathUtilities _extractBodyStrokesFrom:forCharacter:withTransform:]
- +[TypistPathUtilities _extractCenterStemHalfFormStrokesFrom:withTransform:bridgeEndX:]
- +[TypistPathUtilities _extractKhariPaiHalfFormStrokesFrom:withTransform:]
- +[TypistPathUtilities _headlineStartXForCharacter:withPathData:]
- +[TypistPathUtilities _lookupLeftMatraData:forLocale:]
- +[TypistPathUtilities _maxStrokeXInArray:]
- +[TypistPathUtilities _minBodyInkXForPathData:character:]
- +[TypistPathUtilities _processDevanagariCharacter:withPathMap:forLocale:]
- +[TypistPathUtilities _shiftDevanagariPath:forCharacters:]
- +[TypistPathUtilities _synthesizeIrregularRaVowelForMark:withMarkData:raBodyBounds:effectiveStemX:]
- +[TypistPathUtilities _synthesizeLeftMatraCanopy:stemOriginX:targetStemX:]
- +[TypistPathUtilities _synthesizeRephStrokeFromRaData:atAnchorX:]
- -[TypistHWKeyboard _generateKeystrokeStream:appendTypeInterval:]
- -[TypistHWKeyboard _getModifierMaskMap]
- -[TypistHWKeyboard _insertCharacterForKeyCode:logOutput:]
- -[TypistHWKeyboard _insertKey:logOutput:]
- -[TypistHWKeyboard _insertStaticKeys]
- -[TypistHWKeyboard _setupCharacterToKeycodeMap]
- -[TypistHWKeyboard characterToKeycodeMap]
- -[TypistHWKeyboard dealloc]
- -[TypistHWKeyboard generateKeystrokeStream:]
- -[TypistHWKeyboard getHIDKeyboardType]
- -[TypistHWKeyboard hardwareKeyboard]
- -[TypistHWKeyboard hidKeyboardType]
- -[TypistHWKeyboard keyboardCountryCode]
- -[TypistHWKeyboard keyboardLanguageString]
- -[TypistHWKeyboard keyboardLanguage]
- -[TypistHWKeyboard modifierCharMap]
- -[TypistHWKeyboard setCharacterToKeycodeMap:]
- -[TypistHWKeyboard setHardwareKeyboard:]
- -[TypistHWKeyboard setHidKeyboardType:]
- -[TypistHWKeyboard setKeyboardCountryCode:]
- -[TypistHWKeyboard setKeyboardLanguage:]
- -[TypistHWKeyboard setKeyboardLanguageString:]
- -[TypistHWKeyboard setModifierCharMap:]
- -[TypistHWKeyboard setModifierCharMap]
- -[TypistHWKeyboard setUsagePage:]
- -[TypistHWKeyboard usagePage]
- -[TypistHWKeyboard_Deprecated .cxx_destruct]
- -[TypistHWKeyboard_Deprecated TypistHWKeyboardQueue]
- -[TypistHWKeyboard_Deprecated _insertKey:gsKeyInfo:]
- -[TypistHWKeyboard_Deprecated _setupCharacterToKeycodeMap]
- -[TypistHWKeyboard_Deprecated characterToKeycodeMap]
- -[TypistHWKeyboard_Deprecated detach:]
- -[TypistHWKeyboard_Deprecated emulatedKeyboard]
- -[TypistHWKeyboard_Deprecated emulatedModel]
- -[TypistHWKeyboard_Deprecated generateKeystrokeStream:]
- -[TypistHWKeyboard_Deprecated generateKeystrokeStream:position:]
- -[TypistHWKeyboard_Deprecated group]
- -[TypistHWKeyboard_Deprecated hardwareKeyboard]
- -[TypistHWKeyboard_Deprecated hidKeyboardType]
- -[TypistHWKeyboard_Deprecated initWithCountryCode:]
- -[TypistHWKeyboard_Deprecated initWithCountryCode:andPropertyDictionaryAtPath:]
- -[TypistHWKeyboard_Deprecated keyboardCountryCode]
- -[TypistHWKeyboard_Deprecated pressAndHoldKey:completion:]
- -[TypistHWKeyboard_Deprecated releaseKeyPressWithCompletion:]
- -[TypistHWKeyboard_Deprecated setCharacterToKeycodeMap:]
- -[TypistHWKeyboard_Deprecated setEmulatedKeyboard:]
- -[TypistHWKeyboard_Deprecated setEmulatedModel:]
- -[TypistHWKeyboard_Deprecated setGroup:]
- -[TypistHWKeyboard_Deprecated setHardwareKeyboard:]
- -[TypistHWKeyboard_Deprecated setHidKeyboardType:]
- -[TypistHWKeyboard_Deprecated setKeyboardCountryCode:]
- -[TypistHWKeyboard_Deprecated setTypeInterval:]
- -[TypistHWKeyboard_Deprecated setTypistHWKeyboardQueue:]
- -[TypistHWKeyboard_Deprecated typeInterval]
- -[TypistHWKeyboard_Deprecated typeKeyStrokeStream:]
- -[TypistHWKeyboard_Deprecated typeString:completion:]
- -[TypistKeyboard attachHardwareKeyboardWithCountryCode:]
- GCC_except_table102
- GCC_except_table109
- GCC_except_table117
- GCC_except_table119
- GCC_except_table123
- GCC_except_table13
- GCC_except_table19
- GCC_except_table24
- GCC_except_table26
- GCC_except_table33
- GCC_except_table39
- GCC_except_table43
- GCC_except_table45
- GCC_except_table57
- GCC_except_table59
- GCC_except_table61
- GCC_except_table65
- GCC_except_table67
- GCC_except_table70
- GCC_except_table75
- GCC_except_table78
- GCC_except_table83
- GCC_except_table86
- GCC_except_table89
- GCC_except_table92
- GCC_except_table98
- _CFNotificationCenterAddObserver
- _CFNotificationCenterGetDarwinNotifyCenter
- _CFNotificationCenterRemoveEveryObserver
- _CFRunLoopGetMain
- _GSEventSetHardwareKeyboardAttached
- _GSEventSetHardwareKeyboardAttachedWithCountryCodeAndType
- _GSKeyboardGetModifierState
- _GSKeyboardHWKeyboardNormalizeInput
- _GSKeyboardTranslateKeyExtended
- _IOHIDUserDeviceCreate
- _IOHIDUserDeviceHandleReport
- _IOHIDUserDeviceScheduleWithRunLoop
- _IOHIDUserDeviceUnscheduleFromRunLoop
- _OBJC_CLASS_$_TypistHWKeyboard_Deprecated
- _OBJC_IVAR_$_TypistHWKeyboard._characterToKeycodeMap
- _OBJC_IVAR_$_TypistHWKeyboard._hardwareKeyboard
- _OBJC_IVAR_$_TypistHWKeyboard._hidKeyboardType
- _OBJC_IVAR_$_TypistHWKeyboard._keyboardCountryCode
- _OBJC_IVAR_$_TypistHWKeyboard._keyboardLanguage
- _OBJC_IVAR_$_TypistHWKeyboard._keyboardLanguageString
- _OBJC_IVAR_$_TypistHWKeyboard._modifierCharMap
- _OBJC_IVAR_$_TypistHWKeyboard._usagePage
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._TypistHWKeyboardQueue
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._characterToKeycodeMap
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._emulatedKeyboard
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._emulatedModel
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._group
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._hardwareKeyboard
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._hidKeyboardType
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._keyboardCountryCode
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._typeInterval
- _OBJC_METACLASS_$_TypistHWKeyboard_Deprecated
- __AXSFullKeyboardAccessEnabled
- __OBJC_$_CLASS_METHODS_TypistHWKeyboard_Deprecated
- __OBJC_$_CLASS_METHODS_TypistPathUtilities(Hangul)
- __OBJC_$_INSTANCE_METHODS_TypistHWKeyboard_Deprecated
- __OBJC_$_INSTANCE_VARIABLES_TypistHWKeyboard_Deprecated
- __OBJC_$_PROP_LIST_TypistHWKeyboard_Deprecated
- __OBJC_CLASS_RO_$_TypistHWKeyboard_Deprecated
- __OBJC_METACLASS_RO_$_TypistHWKeyboard_Deprecated
- ___33-[TypistHWKeyboard pressKeycode:]_block_invoke
- ___34-[TypistHWKeyboard pressKeycodes:]_block_invoke
- ___38-[TypistHWKeyboard_Deprecated detach:]_block_invoke
- ___38-[TypistHWKeyboard_Deprecated detach:]_block_invoke_2
- ___39-[TypistHWKeyboard _getModifierMaskMap]_block_invoke
- ___39-[TypistHWKeyboard _usagePairsForText:]_block_invoke
- ___42+[TypistHWKeyboard keyboardLayoutValueMap]_block_invoke
- ___44+[TypistHWKeyboard keyboardLanguageValueMap]_block_invoke
- ___44+[TypistHWKeyboard keyboardLanguageValueMap]_block_invoke_2
- ___46+[TypistHWKeyboard_Deprecated modifierCharMap]_block_invoke
- ___51+[TypistHWKeyboard_Deprecated keyboardCountryCodes]_block_invoke
- ___52+[TypistHWKeyboard convertHIDCountryCodeToLanguage:]_block_invoke
- ___53-[TypistHWKeyboard_Deprecated typeString:completion:]_block_invoke
- ___53-[TypistHWKeyboard_Deprecated typeString:completion:]_block_invoke_2
- ___58-[TypistHWKeyboard_Deprecated pressAndHoldKey:completion:]_block_invoke
- ___58-[TypistHWKeyboard_Deprecated pressAndHoldKey:completion:]_block_invoke_2
- ___61+[TypistHWKeyboard _convertKeyboardLanguageToHIDCountryCode:]_block_invoke
- ___61-[TypistHWKeyboard_Deprecated releaseKeyPressWithCompletion:]_block_invoke
- ___61-[TypistHWKeyboard_Deprecated releaseKeyPressWithCompletion:]_block_invoke_2
- ___70-[TypistHWKeyboard pressAndHoldKeys:forDuration:withValidation:after:]_block_invoke
- ___70-[TypistHWKeyboard pressAndHoldKeys:forDuration:withValidation:after:]_block_invoke_2
- ___79-[TypistHWKeyboard_Deprecated initWithCountryCode:andPropertyDictionaryAtPath:]_block_invoke
- ___79-[TypistHWKeyboard_Deprecated initWithCountryCode:andPropertyDictionaryAtPath:]_block_invoke_2
- ___86+[TypistPathUtilities _extractCenterStemHalfFormStrokesFrom:withTransform:bridgeEndX:]_block_invoke
- ___block_descriptor_42_e8_32s_e34_v16?0"<RCPEventStreamComposer>"8ls32l8
- ___block_descriptor_48_e8_32s40bs_e5_v8?0ls32l8s40l8
- ___block_descriptor_56_e8_32s40s48bs_e5_v8?0ls32l8s40l8s48l8
- ___block_descriptor_60_e8_32s40r48r_e5_v8?0ls32l8r40l8r48l8
- ___block_descriptor_64_e8_32s40s48r_e34_v16?0"<RCPEventStreamComposer>"8ls32l8s40l8r48l8
- ___block_descriptor_72_e8_32s40s48s56s64r_e34_v16?0"<RCPEventStreamComposer>"8ls32l8s40l8r64l8s48l8s56l8
- ___block_descriptor_72_e8_32s40s48s56s64r_e34_v16?0"<RCPEventStreamComposer>"8ls32l8s40l8s48l8s56l8r64l8
- ___block_descriptor_80_e8_32s40s48r56r64r_e5_v8?0ls32l8s40l8r48l8r56l8r64l8
- __convertKeyboardLanguageToHIDCountryCode:.countryCodeMap
- __convertKeyboardLanguageToHIDCountryCode:.onceToken
- __getModifierMaskMap.modifierMaskMapDictionary
- __getModifierMaskMap.modifierMaskMapToken
- __setModifierCharMap
- _convertHIDCountryCodeToLanguage:.countryCodeMap
- _convertHIDCountryCodeToLanguage:.onceToken
- _dispatch_after
- _dispatch_group_notify
- _dispatch_queue_attr_make_with_qos_class
- _fgets
- _kAXSFullKeyboardAccessEnabledNotification
- _kCFRunLoopDefaultMode
- _keyboardCountryCodes.keyboardCountryCodes
- _keyboardCountryCodes.onceToken
- _keyboardLanguageValueMap.layoutMap
- _keyboardLanguageValueMap.onceToken
- _keyboardLayoutValueMap.countryCodeMap
- _keyboardLayoutValueMap.onceToken
- _killKbd.buffer
- _malloc_type_calloc
- _modifierCharMap.modifierCharMap
- _modifierCharMap.onceToken
- _pclose
- _popen
CStrings:
+ "\x03"
+ "\r"
+ "\x1b"
+ " legacy %@"
+ "%@ %g %d %d"
+ "%@ (waited %.2fs)."
+ "%@-%@"
+ "%@|%ld"
+ "/System/"
+ "/System/AppleInternal/Library/Frameworks/TypistHandwriting.bundle/strokes.db"
+ "2SetHangul"
+ "4"
+ "<%@ %@ %@ layout %@%@>"
+ "ANSI"
+ "AppleKeyboards did not take %@ within %.1fs."
+ "AppleKeyboards did not take back %@ within %.1fs."
+ "AppleKeyboardsSettingsChangedNotification"
+ "Authenticated"
+ "B24@?0@\"TYUsagePair\"8@\"NSDictionary\"16"
+ "B8@?0"
+ "BatchInterval"
+ "Canadian - CSA"
+ "Candidate [%@] is not visible after scrolling the candidate bar."
+ "Croatian - Standard"
+ "Current"
+ "Delete"
+ "Detaching the hardware keyboard failed: %@"
+ "DeviceOpenedByEventSystem"
+ "DeviceUsage"
+ "DeviceUsagePage"
+ "DeviceUsagePairs"
+ "Dvorak"
+ "GraphicsServices has no keyboard layout named %@."
+ "Hebrew"
+ "ISO"
+ "Italian - Pro"
+ "JIS"
+ "Japanese Keyboard"
+ "KEYBOARD_ORIENTATION"
+ "KEYBOARD_WIDTH"
+ "Landscape"
+ "LastActivityTimestamp"
+ "Latin America"
+ "MAX_SPACE_ERRORS_PER_TEST"
+ "MatchedModes"
+ "More"
+ "No UIKBGetFontAttributesWithSymbolStyle beside UIKBRenderFactory; key fonts are reported unresolved"
+ "No enabled input mode to apply the hardware layout %@ to."
+ "No hardware keyboard attached: unrecognized keyboard language %@."
+ "No hardware keyboard description was given."
+ "No keyboard language has been provided."
+ "Persian"
+ "PreserveTimestamp"
+ "Product"
+ "Reading the language indicator raised %@; the render document lists it as missing"
+ "Shift"
+ "Simplified Chinese Keyboard"
+ "Spanish - ISO"
+ "Swedish - Pro"
+ "Swiss Multilingual Keyboard"
+ "TIErrorGenerator"
+ "TYHardwareKeyboardErrorDomain"
+ "TYParkedHardwareKeyboardLayoutChanges"
+ "TYUntypeableCharacters"
+ "Thai"
+ "The active input mode %@ does not offer the hardware layout %@. It offers %@."
+ "The event system did not open the virtual keyboard service"
+ "The event system did not open the virtual keyboard service. This process holds neither com.apple.private.hid.client.event-dispatch nor its .internal twin, which publishing a virtual HID service requires"
+ "The event system opened the virtual keyboard service 0x%llx but BackBoard did not list it as a keyboard within %.2fs."
+ "The hardware keyboard for keyboard language %@ did not attach: %@"
+ "The hardware layout %@ cannot be applied: this process cannot read the keyboard preferences (AppleKeyboards reads empty, as it does in a sandboxed test runner). TYKeyboardLayoutNameCurrent types with the layout in effect without changing it."
+ "The hold on %@ did not end within %.1f seconds"
+ "The keyboard %@ is not attached."
+ "The keyboard renders %@ while the interface style is %@"
+ "The layout %@ cannot type [%@]."
+ "The system reports no keyboard layout in effect."
+ "The virtual keyboard service 0x%llx was removed but BackBoard still listed it after %.2fs."
+ "Transport"
+ "Turkish"
+ "Typist"
+ "Typist Virtual Keyboard"
+ "TypistHWKeyboard - pressKeycode: [%u] -> %@"
+ "TypistHWKeyboard - pressKeycodes: skipping a row without a page and usage: %@"
+ "TypistKeyHoldTimeoutError"
+ "TypistKeyboardIdentifier"
+ "U.S."
+ "UIKBGetFontAttributesWithSymbolStyle"
+ "UIKeyboardDockItemButton"
+ "UIKeyboardDockView"
+ "US International Keyboard"
+ "USE_DYNAMIC_LAYOUT"
+ "Unrecognized Keyboard Language Identifier (%@)"
+ "WARNING: [KbdRestart] could not look up kbd; not waiting for it to relaunch."
+ "WARNING: [KbdRestart] no new kbd within %.0f s of killing kbd %d. Proceeding anyway."
+ "WARNING: could not look up kbd to confirm it was killed. Proceeding anyway."
+ "WARNING: could not read the process list (errno %d)"
+ "WARNING: killKbd did not confirm kbd termination; keyboard state may be stale"
+ "WARNING: the process list does not show launchd; other processes are hidden from this app"
+ "Zhuyin Bopomofo"
+ "[KbdRestart] kbd %d running %.0f ms after kbd %d was killed"
+ "[TYKeyTranslator]: %@ (physical type %ld) types %lu characters"
+ "[TYKeyboardLayoutChange]: Applying hardware layout %@: %@ -> %@"
+ "[TYKeyboardLayoutChange]: Could not restore a stranded layout change: %@"
+ "[TYKeyboardLayoutChange]: Dropping a layout change a process that is gone left; the setting changed since: %@"
+ "[TYKeyboardLayoutChange]: Not restoring %@: the input mode is no longer enabled."
+ "[TYKeyboardLayoutChange]: Restoring %@ (now %@)"
+ "[TYKeyboardLayoutChange]: Restoring a layout change a process that is gone left: %@"
+ "[TYKeyboardLayoutChange]: This process's current input mode did not take hw=%@ within 1s."
+ "[TYVirtualKeyboardService]: Attached keyboard service 0x%llx %@"
+ "[TYVirtualKeyboardService]: Detached keyboard service 0x%llx"
+ "[TYVirtualKeyboardService]: Service cancelled."
+ "[TYVirtualKeyboardService]: The event system set %@ = %@"
+ "[TypistHWKeyboard - pressAndHoldKeys]: %@ is not a key of %@; skipped."
+ "[TypistHWKeyboard - pressAndHoldKeys]: Generating events -- [(%@)]"
+ "[TypistHWKeyboard - typeString]: Typing -- [%@]"
+ "[TypistHWKeyboard]: %@"
+ "[TypistHWKeyboard]: Detach failed: %@"
+ "[TypistHWKeyboard]: Keyboard %@"
+ "[TypistHWKeyboard]: No key map for %@: %@"
+ "[TypistHWKeyboard]: Replacing the attached legacy keyboard %@ with %@"
+ "[TypistHWKeyboard]: The keyboard for legacy language %@ did not attach: %@"
+ "[TypistHWKeyboard]: The layout %@ cannot type [%@]; skipped."
+ "[TypistHWKeyboard]: pressAndHoldKeys: %@"
+ "[TypistHWKeyboard]: pressKeycode: %@"
+ "[TypistHWKeyboard]: pressKeycodes: %@"
+ "[TypistHWKeyboard]: typeString: %@"
+ "[TypistHWKeyboard]: typeString: no key map for %@: %@"
+ "]["
+ "accessibility"
+ "active"
+ "appearance"
+ "applied"
+ "blur"
+ "boot"
+ "center"
+ "com.apple.TypistFramework"
+ "com.apple.TypistFramework.TYVirtualKeyboardService"
+ "com.apple.TypistFramework.TypistHWKeyboard.delivery"
+ "com.apple.private.hid.client.event-dispatch"
+ "com.apple.private.hid.client.event-dispatch.internal"
+ "dark"
+ "darkerSystemColors"
+ "displayContents"
+ "displayName"
+ "displayStringImage"
+ "drawnStrings"
+ "enabled"
+ "enabledSource"
+ "fallbackDisplayString"
+ "flick gesture"
+ "flipImageHorizontally"
+ "font"
+ "fontName"
+ "fontSize"
+ "fontSizeForSymbolImage"
+ "fontWeight"
+ "fontWidth"
+ "forceImageKeycap"
+ "glass"
+ "hasLanguageIndicator"
+ "hw"
+ "identifier"
+ "inputMode"
+ "isAutoShifted"
+ "isDualString"
+ "isShiftLocked"
+ "isShifted"
+ "items"
+ "kern.bootsessionuuid"
+ "keyName"
+ "keyRender"
+ "keyboardBackground.material"
+ "keyboardDock"
+ "keyboardFrame"
+ "keyplaneName"
+ "keys"
+ "languageIndicator"
+ "light"
+ "matched tap error: '%@' is typed with a %@, which the matched contract does not cover. It takes no draw, so later taps can differ from ACT."
+ "matched tap error: ACT types on %@, letter keys %.2f x %.2f apart"
+ "matched tap error: MAX_SPACE_ERRORS_PER_TEST is outside the matched contract. Typist does not report the keys above the space bar, so ACT's bottom row draws are not made."
+ "matched tap error: could not read ACT's keyboard (%@). Taps keep the error as drawn."
+ "matched tap error: the keyboard data has no padded frames, using key points and rects. Taps can start and spread differently from ACT."
+ "matched tap error: this keyboard's letter keys are %.2f x %.2f apart, errors are stretched by %.3f x %.3f"
+ "material"
+ "minFontSize"
+ "missing"
+ "original"
+ "paddedFrame"
+ "pid"
+ "popup key"
+ "postfix accent key"
+ "q24@?0@\"NSValue\"8@\"NSValue\"16"
+ "reduceTransparency"
+ "resolvedFontName"
+ "resolvedFontSize"
+ "secondaryDisplayStringImages"
+ "secondaryDisplayStrings"
+ "secondaryFonts"
+ "shouldShowIndicator"
+ "slot"
+ "splitFrames"
+ "start"
+ "tapActionRegion"
+ "tapNoiseRepeatCorrelation"
+ "title"
+ "unknown"
+ "usesSymbolImage"
+ "v12@?0B8"
+ "v16@?0@\"NSArray\"8"
+ "v16@?0@\"NSError\"8"
+ "v24@?0@\"NSString\"8S16S20"
+ "v32@?0@\"NSString\"8@\"NSDictionary\"16^B24"
+ "\x7f"
+ "क"
+ "ज"
+ "ञ"
+ "ट"
+ "ठ"
+ "त"
+ "श"
+ "ष"
+ "ी"
+ "ん"
+ "\uf728"
+ "\uf729"
+ "\uf72b"
+ "\uf72c"
+ "\uf72d"
+ "\uf739"
+ "\uf746"
- " %@ wait %@ "
- "### Translated Keys ###\n%@"
- "(%@)"
- "/%@"
- "/%@/%@"
- "/usr/local/bin/pidof kbd"
- "B249"
- "B259"
- "Canada_Bi"
- "Denmark"
- "Detaching hardware keyboard. Tearing down recapInlineplayer."
- "Exiting deatch"
- "Finnish"
- "France"
- "French-Canadian"
- "G"
- "GSKeyboardCreate failed to allocate memory to layout [%@] for language [%@]."
- "Generating hardware keystroke stream for input: [%@]"
- "Germany"
- "HWKeyboardEumlator: Layout: %@, keyboardType: %u"
- "Hardware keystroke stream: %@"
- "J210"
- "J211"
- "J217"
- "J218"
- "J98A"
- "J99A"
- "Japan"
- "Keyboard language set to [%@ - %@]"
- "Korea"
- "Latin-American"
- "Netherland"
- "No"
- "No hardware keyboard reference is attached. It may have been detached."
- "Norway"
- "Portugal"
- "R119"
- "R88"
- "R98"
- "Russia"
- "Setting hidKeyboardType: [%u - %@]"
- "Slovakian"
- "Spain"
- "Sweden"
- "Switzerland"
- "Switzerland_Ge"
- "Taiwan"
- "The character \"%@\" is not in the character map and cannot be normalized to a known character."
- "TurkeyF"
- "TurkeyQ"
- "TypistHWKeyboard - pressKeycode: event stream generated for input: [%ui] → %ui,%ui"
- "TypistHWKeyboard.queue"
- "TypistHWKeyboard: Generated usage pairs with %fs pressDuration, %fs typeInterval"
- "TypistHWKeyboard: _AXSFullKeyboardAccessEnabled: %@"
- "UK-English"
- "US-English"
- "Unable to attach hardware keyboard with language %@"
- "YES - Tab key is treated as modifier"
- "Yes - skipping"
- "[TypistHWKeyboard - pressAndHoldKeys]: Generating events -- [%@]"
- "[TypistHWKeyboard]: No keyboard language has been provided."
- "[TypistHWKeyboard]: Unrecognized Keyboard Language Identifier (%@)"
- "bx %@"
- "bx %@/%@"
- "globeKey"
- "hardwareKeyboard"
- "kIOHIDStandardTypeANSI"
- "kIOHIDStandardTypeISO"
- "kIOHIDStandardTypeJIS"
- "kIOHIDStandardTypeUnspecified"
- "keyCode"
- "keyCode: %#x, characters: %@, unmodifiedCharacters: %@, shiftModifiedCharacters: %@, markedCharacters: %@ \n"
- "keyCode: %#x, shiftModifiedCharacters: %@, dead key: %@, key exists: %@\n"
- "keyCode: %#x, unmodifiedCharacters: %@, dead key: %@, key exists: %@\n"
- "launchRecapQueue"
- "modifier"
- "plist"
```
