## SpringBoard

> `/System/Library/PrivateFrameworks/SpringBoard.framework/SpringBoard`

```diff

-4637.2.17.107.0
-  __TEXT.__text: 0xcb109c
+4637.2.17.110.0
+  __TEXT.__text: 0xcb2130
   __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0xd4f54
-  __TEXT.__const: 0x11f00
-  __TEXT.__oslogstring: 0x7b55d
-  __TEXT.__cstring: 0x93c56
-  __TEXT.__gcc_except_tab: 0x1b4a8
+  __TEXT.__objc_methlist: 0xd5044
+  __TEXT.__const: 0x11ef0
+  __TEXT.__oslogstring: 0x7b6e7
+  __TEXT.__cstring: 0x93c9b
+  __TEXT.__gcc_except_tab: 0x1b4e8
   __TEXT.__ustring: 0x102c
   __TEXT.__dlopen_cstrs: 0x373
-  __TEXT.__unwind_info: 0x34288
+  __TEXT.__unwind_info: 0x342c0
   __TEXT.__eh_frame: 0x48
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
   __DATA_CONST.__const: 0x20618
-  __DATA_CONST.__objc_classlist: 0x5c90
-  __DATA_CONST.__objc_catlist: 0x360
+  __DATA_CONST.__objc_classlist: 0x5c98
+  __DATA_CONST.__objc_catlist: 0x378
   __DATA_CONST.__objc_nlcatlist: 0x8
   __DATA_CONST.__objc_protolist: 0x2ce8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x57ba8
+  __DATA_CONST.__objc_selrefs: 0x57c40
   __DATA_CONST.__objc_protorefs: 0xe0
-  __DATA_CONST.__objc_superrefs: 0x4738
+  __DATA_CONST.__objc_superrefs: 0x4740
   __DATA_CONST.__objc_arraydata: 0x1dc0
-  __DATA_CONST.__got: 0xb500
+  __DATA_CONST.__got: 0xb520
   __AUTH_CONST.__const: 0x11dc8
-  __AUTH_CONST.__cfstring: 0x831e0
-  __AUTH_CONST.__objc_const: 0x2c6a70
+  __AUTH_CONST.__cfstring: 0x83220
+  __AUTH_CONST.__objc_const: 0x2c6c80
   __AUTH_CONST.__weak_auth_got: 0x10
   __AUTH_CONST.__objc_arrayobj: 0x1bf0
   __AUTH_CONST.__objc_doubleobj: 0xba0
   __AUTH_CONST.__objc_intobj: 0x32a0
   __AUTH_CONST.__objc_dictobj: 0x2f8
   __AUTH_CONST.__auth_got: 0x2ed8
-  __AUTH.__objc_data: 0x12570
-  __DATA.__objc_ivar: 0x12088
+  __AUTH.__objc_data: 0x125c0
+  __DATA.__objc_ivar: 0x12094
   __DATA.__data: 0x22820
   __DATA.__bss: 0xd18
   __DATA.__common: 0xa40

   - /usr/lib/libsp.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libutil.dylib
-  Functions: 82895
-  Symbols:   133137
-  CStrings:  26546
+  Functions: 82916
+  Symbols:   133175
+  CStrings:  26554
 
Symbols:
+ +[SBDeviceEmulationController applicationInitializationContext]
+ +[SBDeviceEmulationController deviceContext]
+ +[SBDeviceEmulationController displayContext]
+ -[SBActionHandler init]
+ -[SBActionHandler pkviActionHandler]
+ -[SBActionHandler setPkviActionHandler:]
+ -[SBDeviceApplicationRemoteTransientOverlayViewProvider windowSceneForTransientOverlayViewController:]
+ -[SBInCallPresentationSession inCallTransientOverlayViewController:viewWillTransitionToInterfaceOrientation:withAnimationSettings:]
+ -[SBInCallTransientOverlayViewController _acquireSceneTraitsParticipantIfNeededForWindow:]
+ -[SBInCallTransientOverlayViewController _invalidateSceneTraitsParticipant]
+ -[SBInCallTransientOverlayViewController _presentingWindowScene]
+ -[SBInCallTransientOverlayViewController appendSceneTraitsOrientationSettingsToSceneSettings:]
+ -[SBInCallTransientOverlayViewController viewDidMoveToWindow:shouldAppearOrDisappear:]
+ -[SBSystemGestureManager pencilInteraction:didReceiveTap:]
+ -[SBSystemGestureManager respondsToSelector:]
+ -[SBTransientOverlayScenePresenter windowSceneForTransientOverlayViewController:]
+ -[UISMutableApplicationInitializationContext(DeviceEmulation) sb_configureForDeviceEmulation]
+ -[UISMutableDeviceContext(DeviceEmulation) sb_configureForDeviceEmulation]
+ -[UISMutableDisplayContext(DeviceEmulation) sb_configureForDeviceEmulation]
+ _OBJC_CLASS_$_FBSDeviceEmulationConfiguration
+ _OBJC_CLASS_$_PKPencilVisualIntelligenceAction
+ _OBJC_CLASS_$_PKPencilVisualIntelligenceActionHandler
+ _OBJC_CLASS_$_PKPencilVisualIntelligencePreferences
+ _OBJC_CLASS_$_SBDeviceEmulationController
+ _OBJC_IVAR_$_SBActionHandler._pkviActionHandler
+ _OBJC_IVAR_$_SBInCallTransientOverlayViewController._sceneTraitsDelegate
+ _OBJC_IVAR_$_SBInCallTransientOverlayViewController._sceneTraitsParticipant
+ _OBJC_IVAR_$_SBInCallTransientOverlayViewController._sceneTraitsParticipationInvalidated
+ _OBJC_METACLASS_$_SBDeviceEmulationController
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_UISMutableApplicationInitializationContext_$_DeviceEmulation
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_UISMutableDeviceContext_$_DeviceEmulation
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_UISMutableDisplayContext_$_DeviceEmulation
+ __OBJC_$_CATEGORY_UISMutableApplicationInitializationContext_$_DeviceEmulation
+ __OBJC_$_CATEGORY_UISMutableDeviceContext_$_DeviceEmulation
+ __OBJC_$_CATEGORY_UISMutableDisplayContext_$_DeviceEmulation
+ __OBJC_$_CLASS_METHODS_SBDeviceEmulationController
+ __OBJC_$_CLASS_PROP_LIST_SBDeviceEmulationController
+ __OBJC_CLASS_RO_$_SBDeviceEmulationController
+ __OBJC_METACLASS_RO_$_SBDeviceEmulationController
+ ___131-[SBInCallPresentationSession inCallTransientOverlayViewController:viewWillTransitionToInterfaceOrientation:withAnimationSettings:]_block_invoke
+ ___131-[SBInCallPresentationSession inCallTransientOverlayViewController:viewWillTransitionToInterfaceOrientation:withAnimationSettings:]_block_invoke_2
+ ___90-[SBInCallTransientOverlayViewController _acquireSceneTraitsParticipantIfNeededForWindow:]_block_invoke
+ ___90-[SBInCallTransientOverlayViewController _acquireSceneTraitsParticipantIfNeededForWindow:]_block_invoke_2
- -[SBInCallPresentationSession inCallTransientOverlayViewController:viewWillTransitionSizeWithAnimationSettings:]
- -[SBLockScreenBiometricAuthenticationCoordinator _shouldShowAlertForSeed]
- _OBJC_IVAR_$_SBDashBoardHostedAppViewController._hostContextProviderInvalidatesScene
- ___112-[SBInCallPresentationSession inCallTransientOverlayViewController:viewWillTransitionSizeWithAnimationSettings:]_block_invoke
- ___112-[SBInCallPresentationSession inCallTransientOverlayViewController:viewWillTransitionSizeWithAnimationSettings:]_block_invoke_2
CStrings:
+ "%{public}@: Acquired scene traits participant %{public}@ at level %.1f"
+ "%{public}@: Invalidating scene traits participant %{public}@"
+ "Attempted to enter Split PIP without a display configuration. Bailing."
+ "Attempted to exit Split PIP without a display configuration. Bailing."
+ "File URLs are not accepted as URL drops"
+ "SBAppDrop: Rejecting file URL on URL drop path"
+ "Unable to create redacted display configuration: %@ from configuration:%@"
+ "in-call transient overlay"
```
