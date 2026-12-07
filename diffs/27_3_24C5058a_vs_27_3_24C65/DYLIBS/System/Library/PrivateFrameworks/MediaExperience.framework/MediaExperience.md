## MediaExperience

> `/System/Library/PrivateFrameworks/MediaExperience.framework/MediaExperience`

```diff

 390.9.1.1.2
-  __TEXT.__text: 0x262f7c
+  __TEXT.__text: 0x267a88
   __TEXT.__delay_helper: 0x304
   __TEXT.__lazy_helpers: 0xfc
-  __TEXT.__objc_methlist: 0x8da8
-  __TEXT.__cstring: 0x3a085
-  __TEXT.__const: 0x1d40
-  __TEXT.__gcc_except_tab: 0x50ec
-  __TEXT.__oslogstring: 0x536c6
+  __TEXT.__objc_methlist: 0x8eb8
+  __TEXT.__cstring: 0x3a726
+  __TEXT.__const: 0x1d60
+  __TEXT.__gcc_except_tab: 0x51f0
+  __TEXT.__oslogstring: 0x54d19
   __TEXT.__dlopen_cstrs: 0x613
-  __TEXT.__unwind_info: 0x6180
+  __TEXT.__unwind_info: 0x61e0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x7440
+  __DATA_CONST.__const: 0x7470
   __DATA_CONST.__objc_classlist: 0x348
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5768
+  __DATA_CONST.__objc_selrefs: 0x5810
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x318
   __DATA_CONST.__objc_arraydata: 0xf8
   __DATA_CONST.__got: 0xd58
-  __AUTH_CONST.__const: 0x4ae8
-  __AUTH_CONST.__cfstring: 0x1c900
-  __AUTH_CONST.__objc_const: 0xda08
+  __AUTH_CONST.__const: 0x4b08
+  __AUTH_CONST.__cfstring: 0x1ca60
+  __AUTH_CONST.__objc_const: 0xdae8
   __AUTH_CONST.__weak_auth_got: 0x18
   __AUTH_CONST.__lazy_load_got: 0x10
   __AUTH_CONST.__objc_arrayobj: 0x78

   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__auth_got: 0x0
   __AUTH.__objc_data: 0x19a0
-  __AUTH.__data: 0x630
-  __DATA.__objc_ivar: 0xd20
-  __DATA.__data: 0x1450
-  __DATA.__bss: 0x1408
+  __AUTH.__data: 0x650
+  __DATA.__objc_ivar: 0xd34
+  __DATA.__data: 0x1460
+  __DATA.__bss: 0x1438
   __DATA.__common: 0x5d0
   __DATA_DIRTY.__objc_data: 0x730
   __DATA_DIRTY.__bss: 0xd10

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 10327
-  Symbols:   13822
-  CStrings:  10157
+  Functions: 10393
+  Symbols:   13883
+  CStrings:  10242
 
Symbols:
+ -[MXAirPlayPredictedRoutesRegistry bundleIDForPebbleInitiatedRouteUID:]
+ -[MXAirPlayPredictedRoutesRegistry discoveryTxtRecordForBundleID:]
+ -[MXAirPlayPredictedRoutesRegistry isVoiceBasedConversationApp:]
+ -[MXAirPlayPredictedRoutesRegistry setConversationalAppInfoForBundleID:discoveryTxtRecord:]
+ -[MXAirPlayPredictedRouting handleConnectedPortsDidChange]
+ -[MXAirPlayPredictedRouting isVoiceBasedConversationAppForRouteUID:]
+ -[MXAirPlayPredictedRouting sessionIsPebbleInitiatedVoiceBasedConversationApp:]
+ -[MXAirPlayPredictedRouting setConversationalAppInfoForBundleID:discoveryTxtRecord:]
+ -[MXAirPlayPredictedRouting storeAndActivateBidirectionalAudioEndpoint:session:]
+ -[MXCoreSession bidirectionalAudioEndpoint]
+ -[MXCoreSession isConversationalAppWithConnectedRemoteAudioPorts]
+ -[MXCoreSession isConversationalApp]
+ -[MXCoreSession setBidirectionalAudioEndpoint:]
+ -[MXCoreSession setIsConversationalApp:]
+ -[MXCoreSession setSkipRemoteDeviceControlIsAllowedDidChangeOnInterruption:]
+ -[MXCoreSession skipRemoteDeviceControlIsAllowedDidChangeOnInterruption]
+ -[MXSessionManager(Utilities) doesAnyOtherConversationalAppSessionExist:]
+ -[MXSessionManager(Utilities) interruptActiveNonConversationalAppSessionsWithBundleID:reason:]
+ -[MXSessionManager(Utilities) interruptConversationalAppSession:bundleID:skipRemoteDeviceControlNotification:]
+ -[MXSessionManager(Utilities) postRemoteDeviceControlIsAllowedDidChange:]
+ -[MXSystemController hasEntitlementForRemoteDeviceControlByConversationApp]
+ -[MXSystemController setHasEntitlementForRemoteDeviceControlByConversationApp:]
+ GCC_except_table109
+ GCC_except_table120
+ GCC_except_table128
+ GCC_except_table149
+ GCC_except_table151
+ GCC_except_table28
+ GCC_except_table62
+ GCC_except_table728
+ GCC_except_table84
+ _CFDataGetLength
+ _FigRoutingManagerActivateBidirectionalAudioEndpoint
+ _FigRoutingManagerCreateBidirectionalAudioEndpoint
+ _FigRoutingManagerDeactivateAndDestroyBidirectionalAudioEndpoint
+ _MX_FeatureFlags_IsConversationalAppsEnabled
+ _MX_FeatureFlags_IsConversationalAppsEnabled.isConversationalAppsEnabled
+ _MX_FeatureFlags_IsConversationalAppsEnabled.onceToken
+ _OBJC_IVAR_$_MXAirPlayPredictedRouting.mExpectingConversationalPortsConnection
+ _OBJC_IVAR_$_MXCoreSession._bidirectionalAudioEndpoint
+ _OBJC_IVAR_$_MXCoreSession._isConversationalApp
+ _OBJC_IVAR_$_MXCoreSession._skipRemoteDeviceControlIsAllowedDidChangeOnInterruption
+ _OBJC_IVAR_$_MXSystemController._hasEntitlementForRemoteDeviceControlByConversationApp
+ _OUTLINED_FUNCTION_165
+ _OUTLINED_FUNCTION_166
+ _OUTLINED_FUNCTION_167
+ _OUTLINED_FUNCTION_168
+ _OUTLINED_FUNCTION_169
+ _OUTLINED_FUNCTION_170
+ _TEMP_kFigEndpointFeature_BidirectionalAudio
+ _TEMP_kFigEndpointManagerType_BidirectionalAudio
+ _TEMP_kFigEndpointType_BidirectionalAudio
+ ___62-[MXAirPlayPredictedRoutesRegistry setRoutes:origin:bundleID:]_block_invoke
+ ___72-[MXAirPlayPredictedRouting waitUntilNonPresetPredictedRoutesAreRouted:]_block_invoke
+ ___84-[MXAirPlayPredictedRouting setConversationalAppInfoForBundleID:discoveryTxtRecord:]_block_invoke
+ ___MX_FeatureFlags_IsConversationalAppsEnabled_block_invoke
+ ___getBDAGetEndpointManagerSymbolLoc_block_invoke
+ _cmsDeactivateAndDestroyBidirectionalAudioEndpointIfNeeded
+ _getBDAGetEndpointManagerSymbolLoc.ptr
+ _kFigRoutingContextXPCMsgParam_PredictedRouteDescriptorsOptions_DiscoveryTxtRecord
+ _kFigRoutingContextXPCMsgParam_PredictedRouteDescriptorsOptions_IsVoiceBasedConversationApp
+ _kVirtualAudioPlugInRouteConfigurationConversationalSessionKey_CFString
+ _postRemoteDeviceControlIsAllowedDidChange:.sLastNotifiedRemoteDeviceControlDisallowedReason
+ _routingManager_endpointIsBidirectionalAudio
+ _vaemGetConversationalSessionInputPortID
+ _vaemGetConversationalSessionOutputPortID
+ _vaemSetConversationalSessionInputPortID
+ _vaemSetConversationalSessionOutputPortID
- GCC_except_table108
- GCC_except_table110
- GCC_except_table117
- GCC_except_table119
- GCC_except_table145
- GCC_except_table147
- GCC_except_table727
CStrings:
+ "-CMSUtilities- %s: '%{public}@' will interrupt '%{public}@' because one of them is a conversational app and the other is routed to the default VAD"
+ "-CMSUtilities- %s: Client '%{public}@' is in the background and isn't allowed to start recording clientPID=%{public}@ hasEntitlementToStartRecordingInTheBackground=%{BOOL}u clientPriority=%{public}@} doesInterAppAudio=%{BOOL}u sessionIsResumingRecordingAfterInterruption=%{BOOL}u sessionIsWithinGracePeriodAfterStoppedInBackground=%{BOOL}u sessionAllowedToStartRecordingTemporarily=%{BOOL}u sessionIsConversationalApp=%{BOOL}u"
+ "-CMSessionMgr- %s: '%{public}@' will stop others because a conversational app is involved: isConversationalApp=%{BOOL}u"
+ "-CMSessionMgr- %s: Active conversational app '%{public}@' changed its category to '%{public}@', which is not PlayAndRecord; interrupting it"
+ "-CMSessionMgr- %s: Allow session '%{public}@' activation because it has PebbleInteraction predicted routes and is a conversational app"
+ "-CMSessionMgr- %s: Conversational app '%{public}@' deactivated; deactivating and destroying bidirectional endpoint"
+ "-CMSessionMgr- %s: Disallow session '%{public}@' activation because it has PebbleInteraction predicted routes and it is NOT eligible to become the NowPlayingApp and is not a conversational app"
+ "-CMVAEndptMgr- %s: Caching conversational session input port %u"
+ "-CMVAEndptMgr- %s: Caching conversational session output port %u"
+ "-CMVAEndptMgr- %s: Conversational session input port %u disconnected; clearing cached port"
+ "-CMVAEndptMgr- %s: Conversational session output port %u disconnected; clearing cached port"
+ "-CMVAEndptMgr- %s: Forwarding routeConfiguration to VA because of: conversationalSessionKey"
+ "-CMVAEndptMgr- %s: Overwriting cached conversational session input port '%u' with '%u'"
+ "-CMVAEndptMgr- %s: Overwriting cached conversational session output port '%u' with '%u'"
+ "-CMVAEndptMgr- %s: conversationalSessionKey = '%{public}s'\n"
+ "-CMVAEndptUtl- %s: Not auto routing remote input or output portType"
+ "-FigRoutingManager- %s: MediaExperience created BidirectionalAudioEndpointManager (%p)"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: Activated BidirectionalAudio endpoint"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: BidirectionalAudio endpoint failed - delegate error: %d"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: Completion callback received for Bidirectional Audio endpoint"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: Created BidirectionalAudio endpoint for bundleID='%{public}@'"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: Creating BidirectionalAudio endpoint for bundleID='%{public}@', discoveryTxtRecord %{public}s"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: Deactivating BidirectionalAudio endpoint"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: Destroyed BidirectionalAudio endpoint that was never activated"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: Failed to deactivate BidirectionalAudio endpoint with err=%d"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: Failed to deserialize discoveryTxtRecord for bundleID='%{public}@', error=%{public}@"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: FigEndpointManagerCreateEndpoint failed for bundleID='%{public}@' with err=%d"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: FigEndpointManagerDestroyEndpoint failed for BidirectionalAudio endpoint that was never activated, err=%d"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: FigEndpointManagerDestroyEndpoint failed for BidirectionalAudio endpoint with err=%d"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: FigRoutingManager_iOSActivateEndpoint failed for BidirectionalAudio endpoint, err=%d"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: No BidirectionalAudio FigEndpointManager registered, cannot create endpoint for bundleID='%{public}@'"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: No BidirectionalAudio FigEndpointManager registered, cannot destroy endpoint that was never activated"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: No BidirectionalAudio endpoint to deactivate"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: No discoveryTxtRecord for bundleID='%{public}@', skipping BidirectionalAudio endpoint creation"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: discoveryTxtRecord for bundleID='%{public}@' is %ld bytes, exceeds max %d, rejecting"
+ "-MXAirPlayPredictedRoutesRegistry- %s: Marking BundleID='%{public}@' as a voice-based conversation app, discoveryTxtRecord %{public}@ nil"
+ "-MXAirPlayPredictedRoutesRegistry- %s: bundleIDForPebbleInitiatedRouteUID: routeUID cannot be nil!"
+ "-MXAirPlayPredictedRoutesRegistry- %s: discoveryTxtRecordForBundleID: BundleID cannot be nil!"
+ "-MXAirPlayPredictedRoutesRegistry- %s: isVoiceBasedConversationApp: BundleID cannot be nil!"
+ "-MXAirPlayPredictedRoutesRegistry- %s: setConversationalAppInfoForBundleID: BundleID cannot be nil!"
+ "-MXAirPlayPredictedRouting- %s: Conversational app '%{public}@' has no non-preset predicted routes; not routing via BidirectionalAudio endpoint"
+ "-MXAirPlayPredictedRouting- %s: Deactivating the endpoints on SystemMusic and interrupting its sessions because conversational app '%{public}@' is about to go active"
+ "-MXAirPlayPredictedRouting- %s: Failed to create a BidirectionalAudio endpoint for conversational app '%{public}@'"
+ "-MXAirPlayPredictedRouting- %s: Ignoring connected-ports change: no conversational-app endpoint activation is in progress"
+ "-MXAirPlayPredictedRouting- %s: Not deactivating the endpoints on SystemMusic because they are not the routes of conversational app '%{public}@'; app routeUIDs=%{private}@"
+ "-MXAirPlayPredictedRouting- %s: Session '%{public}@' is already active"
+ "-MXAirPlayPredictedRouting- %s: Session '%{public}@' still holds a BidirectionalAudio endpoint; tearing it down first"
+ "-MXAirPlayPredictedRouting- %s: Waiting for AirPlay remote input and output ports to connect for conversational app '%{public}@'"
+ "-MXSessionManagerUtilities- %s: Conversational-app session '%{public}@' exists"
+ "-MXSessionManagerUtilities- %s: INTERRUPTING conversational app session '%{public}@' because %{public}@"
+ "-MXSessionManagerUtilities- %s: INTERRUPTING non-conversational app session '%{public}@' because %{public}@"
+ "-MXVolumeClient_Common- %s: Conversational session duplex speech output and input ports are present, not posting volume notification to AVVolumeClients"
+ "-MX_FeatureFlags- %s: PebblePlay/ConversationalApps feature is %{public}s"
+ "-[MXAirPlayPredictedRoutesRegistry bundleIDForPebbleInitiatedRouteUID:]"
+ "-[MXAirPlayPredictedRoutesRegistry discoveryTxtRecordForBundleID:]"
+ "-[MXAirPlayPredictedRoutesRegistry isVoiceBasedConversationApp:]"
+ "-[MXAirPlayPredictedRoutesRegistry setConversationalAppInfoForBundleID:discoveryTxtRecord:]"
+ "-[MXAirPlayPredictedRouting handleConnectedPortsDidChange]"
+ "-[MXAirPlayPredictedRouting setConversationalAppInfoForBundleID:discoveryTxtRecord:]"
+ "-[MXAirPlayPredictedRouting storeAndActivateBidirectionalAudioEndpoint:session:]"
+ "-[MXSessionManager(Utilities) doesAnyOtherConversationalAppSessionExist:]"
+ "-[MXSessionManager(Utilities) interruptActiveNonConversationalAppSessionsWithBundleID:reason:]"
+ "-[MXSessionManager(Utilities) interruptConversationalAppSession:bundleID:skipRemoteDeviceControlNotification:]"
+ "20:37:55"
+ "AirPlay remote wireless input and output ports are connected"
+ "AirPlayBidirectionalAudio"
+ "BDAGetEndpointManager"
+ "BidirectionalAudio"
+ "BidirectionalAudio endpoint failed"
+ "ConversationalApps"
+ "DiscoveryTxtRecord"
+ "EndpointType_BidirectionalAudio"
+ "FigRoutingManagerActivateBidirectionalAudioEndpoint"
+ "FigRoutingManagerCreateBidirectionalAudioEndpoint"
+ "FigRoutingManagerDeactivateAndDestroyBidirectionalAudioEndpoint"
+ "IsVoiceBasedConversationApp"
+ "MXAirPlayPredictedRoutesRegistry.m"
+ "MX_FeatureFlags_IsConversationalAppsEnabled_block_invoke"
+ "PebblePlay"
+ "Predicted routes were removed"
+ "cmsDeactivateAndDestroyBidirectionalAudioEndpointIfNeeded"
+ "com.apple.private.mediaexperience.remoteDeviceControlByConversationApp.allow"
+ "conversational session"
+ "is not"
+ "it was marked as a conversational app"
+ "route changed away from AirPlay bidirectional audio"
+ "vaemSetConversationalSessionInputPortID"
+ "vaemSetConversationalSessionOutputPortID"
+ "\xf0\xf0\xf0\xf0\xb1"
- "-CMSUtilities- %s: Client '%{public}@' is in the background and isn't allowed to start recording clientPID=%{public}@ hasEntitlementToStartRecordingInTheBackground=%{BOOL}u clientPriority=%{public}@} doesInterAppAudio=%{BOOL}u sessionIsResumingRecordingAfterInterruption=%{BOOL}u sessionIsWithinGracePeriodAfterStoppedInBackground=%{BOOL}u sessionAllowedToStartRecordingTemporarily=%{BOOL}u"
- "-CMSessionMgr- %s: Disallow session '%{public}@' activation because it has PebbleInteraction predicted routes and it is NOT eligible to become the NowPlayingApp"
- "21:39:38"
- "\xf0\xf0\xf0\xf0\xa1"
```
