## SpringBoard

> `/System/Library/PrivateFrameworks/SpringBoard.framework/SpringBoard`

```diff

-4637.2.17.111.0
-  __TEXT.__text: 0xcb2118
+4637.3.4.101.0
+  __TEXT.__text: 0xcb2e68
   __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0xd5044
-  __TEXT.__const: 0x11ec0
-  __TEXT.__oslogstring: 0x7b6e7
-  __TEXT.__cstring: 0x93c9b
-  __TEXT.__gcc_except_tab: 0x1b4e8
+  __TEXT.__objc_methlist: 0xd50a4
+  __TEXT.__const: 0x11ed0
+  __TEXT.__oslogstring: 0x7b83d
+  __TEXT.__cstring: 0x93cff
+  __TEXT.__gcc_except_tab: 0x1b500
   __TEXT.__ustring: 0x102c
   __TEXT.__dlopen_cstrs: 0x373
-  __TEXT.__unwind_info: 0x342b8
+  __TEXT.__unwind_info: 0x342f0
   __TEXT.__eh_frame: 0x48
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
   __DATA_CONST.__const: 0x20618
-  __DATA_CONST.__objc_classlist: 0x5c98
-  __DATA_CONST.__objc_catlist: 0x378
+  __DATA_CONST.__objc_classlist: 0x5c88
+  __DATA_CONST.__objc_catlist: 0x360
   __DATA_CONST.__objc_nlcatlist: 0x8
   __DATA_CONST.__objc_protolist: 0x2ce8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x57c40
+  __DATA_CONST.__objc_selrefs: 0x57cc0
   __DATA_CONST.__objc_protorefs: 0xe0
   __DATA_CONST.__objc_superrefs: 0x4740
   __DATA_CONST.__objc_arraydata: 0x1dc0
-  __DATA_CONST.__got: 0xb520
+  __DATA_CONST.__got: 0xb528
   __AUTH_CONST.__const: 0x11dc8
-  __AUTH_CONST.__cfstring: 0x83220
-  __AUTH_CONST.__objc_const: 0x2c6c80
+  __AUTH_CONST.__cfstring: 0x832c0
+  __AUTH_CONST.__objc_const: 0x2c6ce8
   __AUTH_CONST.__weak_auth_got: 0x10
   __AUTH_CONST.__objc_arrayobj: 0x1bf0
   __AUTH_CONST.__objc_doubleobj: 0xba0
-  __AUTH_CONST.__objc_intobj: 0x32a0
+  __AUTH_CONST.__objc_intobj: 0x32b8
   __AUTH_CONST.__objc_dictobj: 0x2f8
   __AUTH_CONST.__auth_got: 0x2ed8
-  __AUTH.__objc_data: 0x125c0
-  __DATA.__objc_ivar: 0x12094
+  __AUTH.__objc_data: 0x12570
+  __DATA.__objc_ivar: 0x120d0
   __DATA.__data: 0x22820
   __DATA.__bss: 0xd18
   __DATA.__common: 0xa40
-  __DATA_DIRTY.__objc_data: 0x27830
+  __DATA_DIRTY.__objc_data: 0x277e0
   __DATA_DIRTY.__data: 0x168
   __DATA_DIRTY.__bss: 0x1a90
   __DATA_DIRTY.__common: 0x40

   - /usr/lib/libsp.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libutil.dylib
-  Functions: 82916
-  Symbols:   133175
-  CStrings:  26554
+  Functions: 82935
+  Symbols:   133196
+  CStrings:  26565
 
Symbols:
+ +[SBCaptureHardwareButton isLightPressCaptureEnabled]
+ -[SBApplicationShortcutStore _savedPlistFromDataStore]
+ -[SBCaptureButtonSettings forceLightPressCapture]
+ -[SBCaptureButtonSettings lightPressHapticVolume]
+ -[SBCaptureButtonSettings setForceLightPressCapture:]
+ -[SBCaptureButtonSettings setLightPressHapticVolume:]
+ -[SBCaptureHardwareButton _endLightPressHapticWithResult:]
+ -[SBCaptureHardwareButton _handleButtonDownAtTimestamp:isAccessibilityEvent:isLightPress:]
+ -[SBCaptureHardwareButton _handleButtonDownWithoutSceneOverrideAtTimestamp:isAccessibilityEvent:]
+ -[SBCaptureHardwareButton _handleFullPressAfterLightPressAtTimestamp:]
+ -[SBCaptureHardwareButton _lightPressFeedbackWithVolume:]
+ -[SBCaptureHardwareButton _newLightPressFeedbackGenerator]
+ -[SBCaptureHardwareButton _playLightPressHaptic]
+ -[SBCaptureHardwareButton _updateLightPressCaptureEnabled]
+ -[SBCaptureHardwareButtonFullPressRecognizer .cxx_destruct]
+ -[SBCaptureHardwareButtonFullPressRecognizer _changeIfNeeded]
+ -[SBCaptureHardwareButtonFullPressRecognizer minimumStage]
+ -[SBCaptureHardwareButtonFullPressRecognizer setMinimumStage:]
+ -[SBDisplayItemLayoutAttributesCalculator _sizeByApplyingLayoutRestrictionsToSize:layoutRestrictionInfo:forDisplayItem:layoutAttributes:bounds:screenScale:windowingConfiguration:]
+ -[SBDisplayItemLayoutAttributesCalculator centerForDisplayItem:withLayoutAttributes:windowingConfiguration:]
+ -[SBDisplayItemLayoutAttributesCalculator sizeForDisplayItem:withLayoutAttributes:windowingConfiguration:]
+ -[SBDisplayItemLayoutGrid nearestGridSizeForProposedSize:inBounds:contentOrientation:layoutRestrictionInfo:screenScale:windowingConfiguration:]
+ -[SBLockHardwareButton setSinglePressEndedPressSequence:]
+ -[SBLockHardwareButton singlePressEndedPressSequence]
+ -[SBLockScreenBiometricAuthenticationCoordinator _shouldShowAlertForSeed]
+ -[SBSafeAreaResolverHostComponent _applySafeAreaToSettings:scene:]
+ -[SBSafeAreaResolverHostComponent _isEligibleHostedScene:settings:]
+ -[SBSafeAreaResolverHostComponent scene:willUpdateSettings:]
+ -[SBSceneBarPositionResolverHostComponent _reevaluateBarPositionForScene:settings:]
+ -[SBSceneBarPositionResolverHostComponent scene:willUpdateSettings:]
+ -[_SBDisplayItemDownscalingGrid nearestGridSizeForSize:]
+ -[_SBDisplayItemFixedAspectGrid .cxx_destruct]
+ -[_SBDisplayItemFixedAspectGrid _buildFixedGrid]
+ -[_SBDisplayItemFixedAspectGrid _gridHeightsForSafeHeight:minimumHeight:]
+ -[_SBDisplayItemFixedAspectGrid _gridWidthsForSafeWidth:minimumWidth:]
+ -[_SBDisplayItemFixedAspectGrid initWithBounds:fixedSize:supportsOrthogonalSizes:windowingConfiguration:allowsLetterboxing:]
+ -[_SBDisplayItemFixedAspectGrid maxSize]
+ -[_SBDisplayItemFixedAspectGrid minSize]
+ -[_SBDisplayItemFixedAspectGrid nearestGridSizeForSize:]
+ -[_SBDisplayItemFreeFormGrid .cxx_destruct]
+ -[_SBDisplayItemFreeFormGrid allHeights]
+ -[_SBDisplayItemFreeFormGrid allWidths]
+ -[_SBDisplayItemFreeFormGrid initWithBounds:windowingConfiguration:]
+ -[_SBDisplayItemFreeFormGrid nearestGridSizeForSize:]
+ -[_SBDisplayItemSingleSizeGrid nearestGridSizeForSize:]
+ _OBJC_CLASS_$__UIButtonFeedbackGenerator
+ _OBJC_CLASS_$__UIButtonFeedbackGeneratorConfiguration
+ _OBJC_CLASS_$__UIDiscreteFeedback
+ _OBJC_IVAR_$_SBCaptureButtonSettings._forceLightPressCapture
+ _OBJC_IVAR_$_SBCaptureButtonSettings._lightPressHapticVolume
+ _OBJC_IVAR_$_SBCaptureHardwareButton._lightPressAwaitingFullPress
+ _OBJC_IVAR_$_SBCaptureHardwareButton._lightPressCaptureDefaultObserver
+ _OBJC_IVAR_$_SBCaptureHardwareButton._lightPressCaptureEnabled
+ _OBJC_IVAR_$_SBCaptureHardwareButton._lightPressFeedbackGenerator
+ _OBJC_IVAR_$_SBCaptureHardwareButton._lightPressFullPressDownTimestamp
+ _OBJC_IVAR_$_SBCaptureHardwareButton._lightPressHapticActive
+ _OBJC_IVAR_$_SBCaptureHardwareButtonFullPressRecognizer._activeButtons
+ _OBJC_IVAR_$_SBCaptureHardwareButtonFullPressRecognizer._minimumStage
+ _OBJC_IVAR_$_SBCaptureHardwareButtonFullPressRecognizer._pendingMinimumStage
+ _OBJC_IVAR_$_SBLockHardwareButton._singlePressEndedPressSequence
+ _OBJC_IVAR_$__SBDisplayItemFixedAspectGrid._bounds
+ _OBJC_IVAR_$__SBDisplayItemFixedAspectGrid._heights
+ _OBJC_IVAR_$__SBDisplayItemFixedAspectGrid._widths
+ _OBJC_IVAR_$__SBDisplayItemFixedAspectGrid._windowingConfiguration
+ _OBJC_IVAR_$__SBDisplayItemFreeFormGrid._bounds
+ _OBJC_IVAR_$__SBDisplayItemFreeFormGrid._heights
+ _OBJC_IVAR_$__SBDisplayItemFreeFormGrid._widths
+ _OBJC_IVAR_$__SBDisplayItemFreeFormGrid._windowingConfiguration
+ __OBJC_$_INSTANCE_VARIABLES__SBDisplayItemFreeFormGrid
+ __OBJC_$_PROP_LIST_SBCaptureHardwareButtonFullPressRecognizer
+ __OBJC_$_PROP_LIST__SBDisplayItemFixedAspectGrid
+ __OBJC_$_PROP_LIST__SBDisplayItemFreeFormGrid
+ __OBJC_CLASS_PROTOCOLS_$__SBDisplayItemFixedAspectGrid
+ __OBJC_CLASS_PROTOCOLS_$__SBDisplayItemFreeFormGrid
+ ___180-[SBDeckSwitcherPanGestureWorkspaceTransaction _computeSelectedAppLayoutAndPredictedVisibleScreenRegionForGestureRecognizer:outAppLayout:outPredictedHomeScreenVisibleScreenRegion:]_block_invoke
+ ___218-[SBCaptureHardwareButton initWithActivationManager:suppressionManager:configurationCoordinator:restrictionCoordinator:displayContentModeCoordinator:mainWindowScene:setupManager:authenticationController:HUDController:]_block_invoke_2
+ ___48-[_SBDisplayItemFixedAspectGrid _buildFixedGrid]_block_invoke
+ ___48-[_SBDisplayItemFixedAspectGrid _buildFixedGrid]_block_invoke_2
+ ___97-[SBCaptureHardwareButton _handleButtonDownWithoutSceneOverrideAtTimestamp:isAccessibilityEvent:]_block_invoke
+ ___block_descriptor_73_e8_32s40s48s56s_e5_v8?0ls32l8s40l8s48l8s56l8
+ ___block_descriptor_73_e8_32s40s48s56s_e8_v12?0B8ls32l8s40l8s48l8s56l8
- +[SBDeviceEmulationController applicationInitializationContext]
- +[SBDeviceEmulationController deviceContext]
- +[SBDeviceEmulationController displayContext]
- -[SBCaptureHardwareButton _handleButtonDownAtTimestamp:isAccessibilityEvent:]
- -[SBDisplayItemLayoutAttributesCalculator centerForLayoutAttributes:windowingConfiguration:]
- -[SBDisplayItemLayoutAttributesCalculator sizeForLayoutAttributes:windowingConfiguration:]
- -[SBDisplayItemLayoutGrid nearestGridSizeForProposedSize:countOnStage:inBounds:contentOrientation:layoutRestrictionInfo:screenScale:windowingConfiguration:]
- -[UISMutableApplicationInitializationContext(DeviceEmulation) sb_configureForDeviceEmulation]
- -[UISMutableDeviceContext(DeviceEmulation) sb_configureForDeviceEmulation]
- -[UISMutableDisplayContext(DeviceEmulation) sb_configureForDeviceEmulation]
- -[_SBDisplayItemDownscalingGrid nearestGridSizeForSize:countOnStage:]
- -[_SBDisplayItemFixedAspectGrid _buildFixedGridWithScreenScale:]
- -[_SBDisplayItemFixedAspectGrid _buildGridWithScreenScale:]
- -[_SBDisplayItemFixedAspectGrid initWithBounds:fixedSize:screenScale:supportsOrthogonalSizes:windowingConfiguration:allowsLetterboxing:]
- -[_SBDisplayItemFixedAspectGrid nearestGridSizeForSize:countOnStage:]
- -[_SBDisplayItemFlexibleGrid .cxx_destruct]
- -[_SBDisplayItemFlexibleGrid _buildGridWithScreenScale:]
- -[_SBDisplayItemFlexibleGrid _gridHeightsForSafeHeight:minimumHeight:]
- -[_SBDisplayItemFlexibleGrid _gridWidthsForSafeWidth:minimumWidth:]
- -[_SBDisplayItemFlexibleGrid allHeights]
- -[_SBDisplayItemFlexibleGrid allWidths]
- -[_SBDisplayItemFlexibleGrid initWithBounds:screenScale:windowingConfiguration:]
- -[_SBDisplayItemFlexibleGrid maxSize]
- -[_SBDisplayItemFlexibleGrid minSize]
- -[_SBDisplayItemFlexibleGrid nearestGridSizeForSize:countOnStage:]
- -[_SBDisplayItemFlexibleGrid sizeAtIndexFromFullWidthForBounds:]
- -[_SBDisplayItemFreeFormGrid nearestGridSizeForSize:countOnStage:]
- -[_SBDisplayItemSingleSizeGrid nearestGridSizeForSize:countOnStage:]
- -[_SBDisplayItemSingleSizeGrid sizeAtIndexFromFullWidthForBounds:]
- _OBJC_CLASS_$_FBSDeviceEmulationConfiguration
- _OBJC_CLASS_$_SBDeviceEmulationController
- _OBJC_CLASS_$__SBDisplayItemFlexibleGrid
- _OBJC_IVAR_$__SBDisplayItemFlexibleGrid._bounds
- _OBJC_IVAR_$__SBDisplayItemFlexibleGrid._heights
- _OBJC_IVAR_$__SBDisplayItemFlexibleGrid._settings
- _OBJC_IVAR_$__SBDisplayItemFlexibleGrid._widths
- _OBJC_IVAR_$__SBDisplayItemFlexibleGrid._windowingConfiguration
- _OBJC_METACLASS_$_SBDeviceEmulationController
- _OBJC_METACLASS_$__SBDisplayItemFlexibleGrid
- __OBJC_$_CATEGORY_INSTANCE_METHODS_UISMutableApplicationInitializationContext_$_DeviceEmulation
- __OBJC_$_CATEGORY_INSTANCE_METHODS_UISMutableDeviceContext_$_DeviceEmulation
- __OBJC_$_CATEGORY_INSTANCE_METHODS_UISMutableDisplayContext_$_DeviceEmulation
- __OBJC_$_CATEGORY_UISMutableApplicationInitializationContext_$_DeviceEmulation
- __OBJC_$_CATEGORY_UISMutableDeviceContext_$_DeviceEmulation
- __OBJC_$_CATEGORY_UISMutableDisplayContext_$_DeviceEmulation
- __OBJC_$_CLASS_METHODS_SBDeviceEmulationController
- __OBJC_$_CLASS_PROP_LIST_SBDeviceEmulationController
- __OBJC_$_INSTANCE_METHODS__SBDisplayItemFlexibleGrid
- __OBJC_$_INSTANCE_VARIABLES__SBDisplayItemFlexibleGrid
- __OBJC_$_PROP_LIST__SBDisplayItemFlexibleGrid
- __OBJC_CLASS_PROTOCOLS_$__SBDisplayItemFlexibleGrid
- __OBJC_CLASS_RO_$_SBDeviceEmulationController
- __OBJC_CLASS_RO_$__SBDisplayItemFlexibleGrid
- __OBJC_METACLASS_RO_$_SBDeviceEmulationController
- __OBJC_METACLASS_RO_$__SBDisplayItemFlexibleGrid
- ___64-[_SBDisplayItemFixedAspectGrid _buildFixedGridWithScreenScale:]_block_invoke
- ___64-[_SBDisplayItemFixedAspectGrid _buildFixedGridWithScreenScale:]_block_invoke_2
- ___77-[SBCaptureHardwareButton _handleButtonDownAtTimestamp:isAccessibilityEvent:]_block_invoke
- ___block_descriptor_65_e8_32s40s48s_e8_v12?0B8ls32l8s40l8s48l8
- ___block_descriptor_72_e8_32s40s48s56s_e33_v16?0"FBSMutableSceneSettings"8ls32l8s40l8s48l8s56l8
CStrings:
+ "%{public}@: Failed to securely decode legacy shortcut data: %{public}@"
+ "Capture Button Down (down time: %llu, light press: %{BOOL}d)"
+ "Capture Button full press after light press"
+ "Force Light Press Capture"
+ "Haptic Volume"
+ "Light Press Capture"
+ "Light press capture enabled: %{BOOL}d"
+ "[SBTestAutomationService] Unable to close all open folders while resetting to the home screen."
+ "[button down] Light press with no scene override; waiting for full press (down time: %llu)"
+ "[button up] Light press released without a full press"
+ "captureButtonLightPress"
+ "captureButtonLightPressCaptureEnabled"
+ "forceLightPressCapture"
+ "hapticParameters"
+ "lightPressHapticVolume"
- "Capture Button Down (down time: %llu)"
- "Only expect one Camera Capture Button"
- "SBCaptureHardwareButtonFullPressRecognizer.m"
- "Unable to create redacted display configuration: %@ from configuration:%@"
```
