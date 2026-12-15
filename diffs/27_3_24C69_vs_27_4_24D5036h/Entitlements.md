## 🔑 Entitlements

### filesystem

### AirDropUI

> `/Applications/AirDropUI.app/AirDropUI`

```diff

 	<true/>
 	<key>com.apple.private.messages.collaboration-initiate-send</key>
 	<true/>
+	<key>com.apple.private.network.socket-delegate</key>
+	<true/>
 	<key>com.apple.private.screentime-communication</key>
 	<true/>
 	<key>com.apple.private.security.restricted-application-groups</key>

```
### AppleIDSetupUIService

> `/Applications/AppleIDSetupUIService.app/AppleIDSetupUIService`

```diff

 	<true/>
 	<key>com.apple.cdp.statemachine</key>
 	<true/>
+	<key>com.apple.cdp.utility</key>
+	<true/>
+	<key>com.apple.cdp.walrus</key>
+	<true/>
 	<key>com.apple.coreidvd.digital-presentment.firstpartyclient</key>
 	<true/>
 	<key>com.apple.developer.device-information.user-assigned-device-name</key>

```
### CompanionSetup

> `/Applications/CompanionSetup.app/CompanionSetup`

```diff

 		<key>AddUser</key>
 		<dict>
 			<key>bleRSSIThresholdHint</key>
-			<integer>-45</integer>
+			<integer>-41</integer>
 			<key>denyProductList</key>
 			<array>
 				<string>iPad7,11</string>

 					<key>model</key>
 					<integer>10</integer>
 					<key>rssi</key>
-					<integer>-43</integer>
+					<integer>-41</integer>
 				</dict>
 				<dict>
 					<key>model</key>
 					<integer>11</integer>
 					<key>rssi</key>
-					<integer>-43</integer>
+					<integer>-41</integer>
 				</dict>
 				<dict>
 					<key>rssi</key>

 		<string>com.apple.CompanionSetupKit</string>
 		<string>com.apple.coreaudio</string>
 	</array>
+	<key>com.apple.security.hardened-process</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations.soft-mode</key>
+	<true/>
 	<key>com.apple.security.network.client</key>
 	<true/>
 	<key>com.apple.security.network.server</key>

```
### Diagnostic-8264

> `/Applications/DiagnosticsService.app/PlugIns/Diagnostic-8264.appex/Diagnostic-8264`

```diff

 	<true/>
 	<key>com.apple.gasgauge.user-access-device</key>
 	<true/>
+	<key>com.apple.mobileactivationd.device-identifiers</key>
+	<true/>
+	<key>com.apple.mobileactivationd.spi</key>
+	<true/>
 	<key>com.apple.private.MobileGestalt.AllowedProtectedKeys</key>
 	<array>
 		<string>SerialNumber</string>

 	<true/>
 	<key>com.apple.rootless.volume.iSCPreboot</key>
 	<true/>
+	<key>com.apple.security.attestation.access</key>
+	<true/>
 	<key>com.apple.security.exception.files.absolute-path.read-only</key>
 	<array>
 		<string>/private/var/MobileSoftwareUpdate/MobileAsset/AssetsV2/</string>

 	<key>com.apple.security.exception.mach-lookup.global-name</key>
 	<array>
 		<string>com.apple.corerepair</string>
+		<string>com.apple.mobileactivationd</string>
 	</array>
 	<key>com.apple.security.exception.shared-preference.read-only</key>
 	<array>

```
### SpotlightIndexExtension

> `/Applications/MobilePhone.app/PlugIns/SpotlightIndexExtension.appex/SpotlightIndexExtension`

```diff

 <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
 <plist version="1.0">
 <dict>
+	<key>com.apple.facetimemessagestored.service</key>
+	<array>
+		<string>access-facetime-messaging</string>
+	</array>
 	<key>com.apple.private.corespotlight.bundleid</key>
 	<string>com.apple.mobilephone</string>
 	<key>com.apple.private.corespotlight.internal</key>
 	<true/>
 	<key>com.apple.security.app-sandbox</key>
 	<true/>
+	<key>com.apple.security.exception.mach-lookup.global-name</key>
+	<array>
+		<string>com.apple.facetimemessagestored.service</string>
+	</array>
 	<key>com.apple.security.exception.shared-preference.read-write</key>
 	<array>
 		<string>com.apple.CallHistorySyncHelper</string>

```
### PASViewService

> `/Applications/PASViewService.app/PASViewService`

```diff

 	<true/>
 	<key>com.apple.cdp.statemachine</key>
 	<true/>
+	<key>com.apple.cdp.utility</key>
+	<true/>
+	<key>com.apple.cdp.walrus</key>
+	<true/>
 	<key>com.apple.coreidvd.digital-presentment.firstpartyclient</key>
 	<true/>
 	<key>com.apple.developer.device-information.user-assigned-device-name</key>

```
### SafariViewService

> `/Applications/SafariViewService.app/SafariViewService`

```diff

 	</array>
 	<key>com.apple.private.webinspector.proxy-application</key>
 	<true/>
+	<key>com.apple.private.webkit.presenting-application-audit-token</key>
+	<true/>
 	<key>com.apple.private.webkit.pushbundle</key>
 	<true/>
 	<key>com.apple.private.webkit.webpush</key>

```
### StickersUltraExtension

> `/Applications/StickersUltra.app/PlugIns/StickersUltraExtension.appex/StickersUltraExtension`

```diff

 	<true/>
 	<key>com.apple.private.hid.client.event-monitor</key>
 	<true/>
+	<key>com.apple.private.security.storage.os_eligibility.readonly</key>
+	<true/>
 	<key>com.apple.private.stickers</key>
 	<true/>
 	<key>com.apple.private.tcc.allow</key>

 	</array>
 	<key>com.apple.security.app-sandbox</key>
 	<true/>
+	<key>com.apple.security.exception.files.absolute-path.read-only</key>
+	<array>
+		<string>/private/var/db/os_eligibility/eligibility.plist</string>
+		<string>/private/var/db/eligibilityd/eligibility.plist</string>
+	</array>
 	<key>com.apple.security.exception.files.home-relative-path.read-only</key>
 	<array>
 		<string>/Library/Caches/PassKit/</string>

```
### StickersUltra

> `/Applications/StickersUltra.app/StickersUltra`

```diff

 	<true/>
 	<key>com.apple.private.hid.client.event-monitor</key>
 	<true/>
+	<key>com.apple.private.security.storage.os_eligibility.readonly</key>
+	<true/>
 	<key>com.apple.private.stickers</key>
 	<true/>
 	<key>com.apple.private.tcc.allow</key>

 	</array>
 	<key>com.apple.security.app-sandbox</key>
 	<true/>
+	<key>com.apple.security.exception.files.absolute-path.read-only</key>
+	<array>
+		<string>/private/var/db/os_eligibility/eligibility.plist</string>
+		<string>/private/var/db/eligibilityd/eligibility.plist</string>
+	</array>
 	<key>com.apple.security.exception.files.home-relative-path.read-only</key>
 	<array>
 		<string>/Library/Caches/PassKit/</string>

```
### SpringBoard

> `/System/Library/CoreServices/SpringBoard.app/SpringBoard`

```diff

 	<true/>
 	<key>com.apple.private.usernotifications.event-service</key>
 	<true/>
+	<key>com.apple.private.usernotifications.response-delivery</key>
+	<true/>
 	<key>com.apple.private.usernotifications.settings</key>
 	<array>
 		<string>read</string>

```

### 🆕 PCCRouterInferenceExtension

> `/System/Library/ExtensionKit/Extensions/PCCRouterInferenceExtension.appex/PCCRouterInferenceExtension`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>application-identifier</key>
	<string>com.apple.lighthouse.PCCRouterInferenceExtension</string>
	<key>com.apple.aned.private.ANEAccess.allow</key>
	<true/>
	<key>com.apple.assistant.settings</key>
	<true/>
	<key>com.apple.private.assets.accessible-asset-types</key>
	<array>
		<string>com.apple.MobileAsset.UAF.IF.Planner</string>
	</array>
	<key>com.apple.private.biome.client-identifier</key>
	<string>com.apple.lighthouse.PCCRouterInferenceExtension</string>
	<key>com.apple.private.biome.read-only</key>
	<array>
		<string>IntelligenceFlow.Transcript.Datastream</string>
	</array>
	<key>com.apple.private.biome.writer</key>
	<array>
		<string>Lighthouse.Ledger.TaskCustomEvent</string>
	</array>
	<key>com.apple.private.intelligenceplatform.use-cases</key>
	<dict>
		<key>LighthouseInference</key>
		<dict>
			<key>Streams</key>
			<array>
				<string>IntelligenceFlow.Transcript.Datastream</string>
			</array>
		</dict>
		<key>MLHostTelemetry</key>
		<dict>
			<key>Streams</key>
			<array>
				<string>Lighthouse.Ledger.TaskCustomEvent</string>
			</array>
		</dict>
	</dict>
	<key>com.apple.security.app-sandbox</key>
	<true/>
	<key>com.apple.security.exception.files.absolute-path.read-only</key>
	<array>
		<string>/private/var/MobileAsset/AssetsV2/locks/com.apple.UnifiedAssetFramework/</string>
		<string>/private/var/MobileAsset/AssetsV2/com_apple_MobileAsset_UAF_IF_Planner/</string>
		<string>/private/var/MobileAsset/PreinstalledAssetsV2/InstallWithOs/com_apple_MobileAsset_UAF_IF_Planner/</string>
		<string>/System/Library/PreinstalledAssetsV2/RequiredByOs/com_apple_MobileAsset_UAF_IF_Planner/</string>
	</array>
	<key>com.apple.security.exception.files.home-relative-path.read-only</key>
	<array>
		<string>/Library/UnifiedAssetFramework/</string>
	</array>
	<key>com.apple.security.exception.mach-lookup.global-name</key>
	<array>
		<string>com.apple.biome.PublicStreamAccessService</string>
		<string>com.apple.siri.analytics.assistant</string>
		<string>com.apple.analyticsd</string>
		<string>com.apple.mobileassetd.v2</string>
		<string>com.apple.mobileasset.autoasset</string>
		<string>com.apple.appleneuralengine</string>
	</array>
	<key>com.apple.security.exception.shared-preference.read-only</key>
	<array>
		<string>com.apple.UnifiedAssetFramework</string>
		<string>com.apple.lighthouse.pccrouter</string>
	</array>
	<key>com.apple.security.iokit-user-client-class</key>
	<array>
		<string>H11ANEInDirectPathClient</string>
		<string>IOSurfaceRootUserClient</string>
	</array>
</dict>
</plist>

```
### PhotosClockPoster

> `/System/Library/ExtensionKit/Extensions/PhotosClockPoster.appex/PhotosClockPoster`

```diff

 	<string>com.apple.Rushmore</string>
 	<key>com.apple.private.coreservices.canmaplsdatabase</key>
 	<true/>
+	<key>com.apple.private.photos.XPCStoreOptIn</key>
+	<true/>
+	<key>com.apple.private.photos.XPCStoreUnrestricted</key>
+	<true/>
 	<key>com.apple.private.photos.allowassetexpunge</key>
 	<true/>
 	<key>com.apple.private.photos.allowcollectionshare</key>

```
### PhotosMemoriesPoster

> `/System/Library/ExtensionKit/Extensions/PhotosMemoriesPoster.appex/PhotosMemoriesPoster`

```diff

 	<true/>
 	<key>com.apple.private.photoanalysisd.access</key>
 	<true/>
+	<key>com.apple.private.photos.XPCStoreOptIn</key>
+	<true/>
+	<key>com.apple.private.photos.XPCStoreUnrestricted</key>
+	<true/>
 	<key>com.apple.private.photos.allowassetexpunge</key>
 	<true/>
 	<key>com.apple.private.photos.allowcollectionshare</key>

```
### ProductPageExtension

> `/System/Library/ExtensionKit/Extensions/ProductPageExtension.appex/ProductPageExtension`

```diff

 		<string>com.apple.aa.identity.xpc</string>
 		<string>com.apple.servicesintelligenced</string>
 		<string>com.apple.amsondevicestoraged.xpc</string>
+		<string>com.apple.feedbackd.centralized-feedback</string>
 	</array>
 	<key>com.apple.security.exception.shared-preference.read-only</key>
 	<array>

```
### SubscribePageExtension

> `/System/Library/ExtensionKit/Extensions/SubscribePageExtension.appex/SubscribePageExtension`

```diff

 		<string>com.apple.aa.identity.xpc</string>
 		<string>com.apple.servicesintelligenced</string>
 		<string>com.apple.amsondevicestoraged.xpc</string>
+		<string>com.apple.feedbackd.centralized-feedback</string>
 	</array>
 	<key>com.apple.security.exception.shared-preference.read-only</key>
 	<array>

```
### TGOnDeviceInferenceProviderService

> `/System/Library/ExtensionKit/Extensions/TGOnDeviceInferenceProviderService.appex/TGOnDeviceInferenceProviderService`

```diff

 		<string>H11ANEInDirectPathClient</string>
 		<string>IOSurfaceAcceleratorClient</string>
 		<string>ANEClientHintsUserClient</string>
+		<string>PVAIDeviceUserClient</string>
 	</array>
 	<key>com.apple.security.exception.mach-lookup.global-name</key>
 	<array>

 		<string>IOSurfaceRootUserClient</string>
 		<string>AGXDeviceUserClient</string>
 		<string>H11ANEInDirectPathClient</string>
+		<string>PVAIDeviceUserClient</string>
 		<string>IOSurfaceAcceleratorClient</string>
 	</array>
 	<key>com.apple.security.system-groups</key>

```
### spotlightknowledged

> `/System/Library/Frameworks/CoreSpotlight.framework/spotlightknowledged`

```diff

 					<key>mode</key>
 					<string>read-only</string>
 				</dict>
+				<key>Siri.ConversationRecap</key>
+				<dict>
+					<key>mode</key>
+					<string>read-only</string>
+				</dict>
 				<key>Siri.Transcript.Conversation</key>
 				<dict>
 					<key>mode</key>

```
### CommCenter

> `/System/Library/Frameworks/CoreTelephony.framework/Support/CommCenter`

```diff

 		<string>com.apple.AutoWake.xml</string>
 		<string>com.apple.radios.plist</string>
 	</array>
+	<key>com.apple.TapToRadarKit.service-access</key>
+	<true/>
 	<key>com.apple.abm.cellularcert.allow</key>
 	<true/>
 	<key>com.apple.abm.helper.mobile.allow</key>

```
### coreauthd

> `/System/Library/Frameworks/LocalAuthentication.framework/Support/coreauthd`

```diff

 	<true/>
 	<key>com.apple.private.ctk.token-access.allow</key>
 	<true/>
+	<key>com.apple.private.darwin-notification.restrict-post.LocalAuthentication.ui.dismissed</key>
+	<true/>
+	<key>com.apple.private.darwin-notification.restrict-post.LocalAuthentication.ui.presented</key>
+	<true/>
 	<key>com.apple.private.hid.client.event-filter</key>
 	<true/>
 	<key>com.apple.private.intelligenceplatform.client-identifier</key>

```
### translationd

> `/System/Library/Frameworks/Translation.framework/translationd`

```diff

 	<true/>
 	<key>com.apple.private.feedbacklogger</key>
 	<true/>
+	<key>com.apple.private.kernel.work-interval</key>
+	<true/>
 	<key>com.apple.private.network.socket-delegate</key>
 	<true/>
 	<key>com.apple.private.sandbox.profile:embedded</key>

 	</array>
 	<key>com.apple.private.security.storage.MobileAssetGenerativeModels</key>
 	<true/>
+	<key>com.apple.private.security.storage.os_eligibility.readonly</key>
+	<true/>
 	<key>com.apple.private.speech.synthesis.custom.voices.allow</key>
 	<true/>
 	<key>com.apple.security.application-groups</key>

 		<string>/System/Library/PreinstalledAssetsV2/RequiredByOs/com_apple_MobileAsset_UAF_FM_Overrides/</string>
 		<string>/System/Library/PreinstalledAssetsV2/RequiredByOs/com_apple_MobileAsset_UAF_Translation_MMAssets/</string>
 		<string>/private/var/mobile/Library/com.apple.modelcatalog/sideload/</string>
+		<string>/private/var/db/os_eligibility/eligibility.plist</string>
+		<string>/private/var/db/eligibilityd/eligibility.plist</string>
 	</array>
 	<key>com.apple.security.exception.files.home-relative-path.read-write</key>
 	<array>

```
### appstored

> `/System/Library/PrivateFrameworks/AppStoreDaemon.framework/Support/appstored`

```diff

 	<true/>
 	<key>com.apple.private.security.storage.os_eligibility.readonly</key>
 	<true/>
+	<key>com.apple.private.sessionkit.custom-platter-target</key>
+	<true/>
+	<key>com.apple.private.sessionkit.sessionRequest</key>
+	<true/>
 	<key>com.apple.private.storekit</key>
 	<array>
 		<string>ExternalGateway</string>

 		<string>com.apple.ScreenTimeAgent.private</string>
 		<string>com.apple.ScreenTimeSettingsAgent.private</string>
 		<string>com.apple.appmanagedfeatures.configuration</string>
+		<string>com.apple.sessionservices</string>
 	</array>
 	<key>com.apple.security.exception.shared-preference.read-only</key>
 	<array>

```
### amsaccountsd

> `/System/Library/PrivateFrameworks/AppleMediaServices.framework/amsaccountsd`

```diff

 	<array>
 		<string>com.apple.applemediaservices.multiuser</string>
 		<string>com.apple.applemediaservices.multiuser.qa</string>
+		<string>com.apple.ist.aml.ageassurance</string>
 	</array>
 	<key>com.apple.developer.icloud-services</key>
 	<array>

 	<true/>
 	<key>com.apple.private.cfnetwork.har-capture-amp</key>
 	<true/>
+	<key>com.apple.private.cloudkit.buddyAccess</key>
+	<true/>
 	<key>com.apple.private.cloudkit.masquerade</key>
 	<true/>
 	<key>com.apple.private.cloudkit.serviceNameForContainerMap</key>

```
### akd

> `/System/Library/PrivateFrameworks/AuthKit.framework/akd`

```diff

 	<true/>
 	<key>com.apple.cdp.statemachine</key>
 	<true/>
+	<key>com.apple.cdp.telemetry</key>
+	<true/>
 	<key>com.apple.cdp.utility</key>
 	<true/>
 	<key>com.apple.cdp.walrus</key>

 		<string>com.apple.AuthKit.AgeRangeSettingsCache</string>
 		<string>com.apple.AuthKit</string>
 	</array>
+	<key>com.apple.security.hardened-process</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations.soft-mode</key>
+	<true/>
 	<key>com.apple.security.iokit-user-client-class</key>
 	<array>
 		<string>AvpFairPlayUserClient</string>

```
### CategoriesService

> `/System/Library/PrivateFrameworks/Categories.framework/XPCServices/CategoriesService.xpc/CategoriesService`

```diff

 	<true/>
 	<key>fairplay-client</key>
 	<string>511712240</string>
+	<key>keychain-access-groups</key>
+	<array>
+		<string>apple</string>
+	</array>
 </dict>
 </plist>
 

```
### com.apple.sbd

> `/System/Library/PrivateFrameworks/CloudServices.framework/Helpers/com.apple.sbd`

```diff

 	<array>
 		<string>UniqueDeviceID</string>
 	</array>
+	<key>com.apple.private.darwin-notification.restrict-post.EscrowSecurityAlert.reset</key>
+	<true/>
 	<key>com.apple.private.escrow-update</key>
 	<true/>
 	<key>com.apple.private.iaaccounts</key>

```
### corespeechd

> `/System/Library/PrivateFrameworks/CoreSpeech.framework/corespeechd`

```diff

 	<true/>
 	<key>com.apple.assistant.analytics</key>
 	<true/>
+	<key>com.apple.assistant.audio-session-assertion</key>
+	<true/>
 	<key>com.apple.assistant.client</key>
 	<true/>
 	<key>com.apple.assistant.dictation</key>

 	<true/>
 	<key>com.apple.managedconfiguration.profiled.profile-list-read</key>
 	<true/>
+	<key>com.apple.mediaremote.virtual-voice-input</key>
+	<true/>
 	<key>com.apple.mkb.usersession.info</key>
 	<true/>
 	<key>com.apple.nano.nanoregistry.generalaccess</key>

 		<string>com.apple.corespeech.mockremoteplugin.xpc</string>
 		<string>com.apple.systemstatus.activityattribution</string>
 		<string>com.apple.assistant.multiuser.service</string>
+		<string>com.apple.assistant.audio-session-assertion</string>
 		<string>com.apple.callkit.callcontrollerhost</string>
 		<string>com.apple.siri.morphunassetsupdaterd</string>
 		<string>com.apple.homehubd.manage</string>

```
### suggestd

> `/System/Library/PrivateFrameworks/CoreSuggestions.framework/suggestd`

```diff

 		<string>handleMap</string>
 		<string>hasAssociationSubgraph</string>
 	</array>
+	<key>com.apple.private.intents.delivery</key>
+	<true/>
 	<key>com.apple.private.network.socket-delegate</key>
 	<true/>
 	<key>com.apple.private.reversetemplated</key>

```
### IDSDiagnosticExtension

> `/System/Library/PrivateFrameworks/DiagnosticExtensions.framework/PlugIns/IDSDiagnosticExtension.appex/IDSDiagnosticExtension`

```diff

 	<string>com.apple.DiagnosticExtensions.IDSDiagnosticExtension</string>
 	<key>com.apple.private.ids.diagnosticextension</key>
 	<true/>
+	<key>com.apple.private.logging.diagnostic</key>
+	<true/>
 	<key>com.apple.security.app-sandbox</key>
 	<true/>
 	<key>com.apple.security.exception.mach-lookup.global-name</key>

```
### identityservicesd

> `/System/Library/PrivateFrameworks/IDS.framework/identityservicesd.app/identityservicesd`

```diff

 	<true/>
 	<key>com.apple.private.security.storage.IdentityServices</key>
 	<true/>
+	<key>com.apple.private.sharing.hotspot</key>
+	<true/>
 	<key>com.apple.private.skywalk.observe-stats</key>
 	<true/>
 	<key>com.apple.private.skywalk.register-kernel-pipe</key>

```
### mediaremoted

> `/System/Library/PrivateFrameworks/MediaRemote.framework/Support/mediaremoted`

```diff

 	<array>
 		<string>NULL/DeviceName</string>
 	</array>
+	<key>com.apple.private.mediaexperience.endpointuiagent.allow</key>
+	<true/>
 	<key>com.apple.private.mediaexperience.personallyidentifiableinformation.allow</key>
 	<true/>
 	<key>com.apple.private.musicd.client</key>

```
### RemindersNotificationContentExtension

> `/System/Library/PrivateFrameworks/ReminderKit.framework/PlugIns/RemindersNotificationContentExtension.appex/RemindersNotificationContentExtension`

```diff

 	<true/>
 	<key>com.apple.private.coreservices.canopenactivity</key>
 	<true/>
+	<key>com.apple.private.remindd</key>
+	<array>
+		<string>store</string>
+	</array>
 	<key>com.apple.security.application-groups</key>
 	<array>
 		<string>group.com.apple.reminders</string>

```
### com.apple.ReminderKitUI.ReminderCreationViewService

> `/System/Library/PrivateFrameworks/ReminderKitUI.framework/PlugIns/com.apple.ReminderKitUI.ReminderCreationViewService.appex/com.apple.ReminderKitUI.ReminderCreationViewService`

```diff

 	<true/>
 	<key>com.apple.private.coreservices.canmaplsdatabase</key>
 	<true/>
+	<key>com.apple.private.remindd</key>
+	<array>
+		<string>store</string>
+	</array>
 	<key>com.apple.private.security.container-required</key>
 	<true/>
 	<key>com.apple.private.suggestions.contacts</key>

```
### STSXPCHelper

> `/System/Library/PrivateFrameworks/STSXPCHelperClient.framework/XPCServices/STSXPCHelper.xpc/STSXPCHelper`

```diff

 		<string>com.apple.wifip2pd</string>
 		<string>com.apple.private.corewifi-xpc</string>
 	</array>
+	<key>com.apple.security.hardened-process</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations.soft-mode</key>
+	<true/>
 	<key>com.apple.security.network.client</key>
 	<true/>
 	<key>com.apple.security.network.servier</key>

```
### callservicesd

> `/System/Library/PrivateFrameworks/TelephonyUtilities.framework/callservicesd`

```diff

 	<true/>
 	<key>com.apple.developer.homekit</key>
 	<true/>
-	<key>com.apple.developer.icloud-container-identifiers</key>
-	<array>
-		<string>com.apple.facetime</string>
-	</array>
-	<key>com.apple.developer.icloud-services</key>
-	<array>
-		<string>CloudDocuments</string>
-	</array>
 	<key>com.apple.developer.notificationcenter-identifiers</key>
 	<array>
 		<string>com.apple.facetime</string>
 		<string>com.apple.Photos</string>
 	</array>
-	<key>com.apple.developer.ubiquity-container-identifiers</key>
-	<array>
-		<string>com.apple.facetime</string>
-	</array>
 	<key>com.apple.duet.expertcenter.consumer</key>
 	<true/>
 	<key>com.apple.facetimed</key>

 	<true/>
 	<key>com.apple.private.carkit.dnd</key>
 	<true/>
-	<key>com.apple.private.clouddocs.auto-accept-share</key>
-	<true/>
-	<key>com.apple.private.clouddocs.sharing.private-interface</key>
-	<true/>
 	<key>com.apple.private.contacts</key>
 	<true/>
 	<key>com.apple.private.contactsui</key>

 	<array>
 		<string>com.apple.private.alloy.dropin.communication</string>
 		<string>com.apple.private.alloy.facetime.multi</string>
-		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.facetime.video</string>
 		<string>com.apple.private.alloy.facetime.lp</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>

 	<array>
 		<string>com.apple.private.alloy.dropin.communication</string>
 		<string>com.apple.private.alloy.facetime.multi</string>
-		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.facetime.video</string>
 		<string>com.apple.private.alloy.facetime.lp</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>

 	<array>
 		<string>com.apple.private.alloy.dropin.communication</string>
 		<string>com.apple.private.alloy.facetime.multi</string>
-		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.facetime.sync</string>
 	</array>
 	<key>com.apple.private.ids.remoteurlconnection</key>

 	<array>
 		<string>com.apple.private.alloy.dropin.communication</string>
 		<string>com.apple.private.alloy.facetime.multi</string>
-		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>
 		<string>com.apple.private.alloy.phonecontinuity.ping</string>
 		<string>com.apple.private.alloy.facetime.video</string>

 	<array>
 		<string>com.apple.private.alloy.dropin.communication</string>
 		<string>com.apple.private.alloy.facetime.multi</string>
-		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>
 		<string>com.apple.private.alloy.phonecontinuity.ping</string>
 		<string>com.apple.private.alloy.facetime.video</string>

 	<array>
 		<string>com.apple.private.alloy.dropin.communication</string>
 		<string>com.apple.private.alloy.facetime.multi</string>
-		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>
 		<string>com.apple.private.alloy.phonecontinuity.ping</string>
 		<string>com.apple.private.alloy.facetime.video</string>

 	<array>
 		<string>com.apple.default-app.phone</string>
 	</array>
-	<key>com.apple.private.librarian.container-proxy</key>
-	<true/>
 	<key>com.apple.private.lockdown.finegrained-get</key>
 	<array>
 		<string>NULL/ActivationState</string>

 	<true/>
 	<key>com.apple.private.security.storage.Messages</key>
 	<true/>
-	<key>com.apple.private.security.storage.MobileDocuments</key>
-	<true/>
 	<key>com.apple.private.security.storage.Voicemail</key>
 	<true/>
 	<key>com.apple.private.security.storage.os_eligibility.readonly</key>

```
### useractivityd

> `/System/Library/PrivateFrameworks/UserActivity.framework/Agents/useractivityd`

```diff

 		<string>com.apple.tccd</string>
 		<string>com.apple.tccd.system</string>
 	</array>
+	<key>com.apple.security.hardened-process</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations.soft-mode</key>
+	<true/>
 	<key>com.apple.security.temporary-exception.iokit-user-client-class</key>
 	<array>
 		<string>IOUserUserClient</string>

```
### ShortcutsIntents

> `/System/Library/PrivateFrameworks/WorkflowKit.framework/PlugIns/ShortcutsIntents.appex/ShortcutsIntents`

```diff

 		<string>com.apple.donotdisturb.service.non-launching</string>
 		<string>com.apple.familycircle.agent</string>
 		<string>com.apple.frontboard.systemappservices</string>
+		<string>com.apple.generativeexperiences.ExternalPartnerCredentialStorage</string>
 		<string>com.apple.generativeexperiences.ExternalProviderService</string>
 		<string>com.apple.generativeexperiences.ExternalProviderTCCManagingXPC</string>
 		<string>com.apple.generativeexperiences.availabilityService</string>

```
### BackgroundShortcutRunner

> `/System/Library/PrivateFrameworks/WorkflowKit.framework/XPCServices/BackgroundShortcutRunner.xpc/BackgroundShortcutRunner`

```diff

 		<string>com.apple.extensionkitservice</string>
 		<string>com.apple.fairplayd.versioned</string>
 		<string>com.apple.familycircle.agent</string>
+		<string>com.apple.generativeexperiences.ExternalPartnerCredentialStorage</string>
 		<string>com.apple.generativeexperiences.ExternalProviderService</string>
 		<string>com.apple.generativeexperiences.ExternalProviderTCCManagingXPC</string>
 		<string>com.apple.generativeexperiences.availabilityService</string>

```
### AddShortcutExtension

> `/System/Library/PrivateFrameworks/WorkflowUI.framework/PlugIns/AddShortcutExtension.appex/AddShortcutExtension`

```diff

 		<string>com.apple.donotdisturb.service.non-launching</string>
 		<string>com.apple.familycircle.agent</string>
 		<string>com.apple.feedbackd.centralized-feedback</string>
+		<string>com.apple.generativeexperiences.ExternalPartnerCredentialStorage</string>
 		<string>com.apple.generativeexperiences.ExternalProviderService</string>
 		<string>com.apple.generativeexperiences.ExternalProviderTCCManagingXPC</string>
 		<string>com.apple.homed.xpc</string>

```
### SystemActionConfigurationExtension

> `/System/Library/PrivateFrameworks/WorkflowUI.framework/PlugIns/SystemActionConfigurationExtension.appex/SystemActionConfigurationExtension`

```diff

 		<string>com.apple.calaccessd</string>
 		<string>com.apple.controlcenter.remoteservice</string>
 		<string>com.apple.coreduetd.knowledge</string>
+		<string>com.apple.generativeexperiences.ExternalPartnerCredentialStorage</string>
 		<string>com.apple.generativeexperiences.ExternalProviderService</string>
 		<string>com.apple.generativeexperiences.ExternalProviderTCCManagingXPC</string>
 		<string>com.apple.itunescloudd.xpc</string>

```
### WidgetConfigurationExtension

> `/System/Library/PrivateFrameworks/WorkflowUI.framework/PlugIns/WidgetConfigurationExtension.appex/WidgetConfigurationExtension`

```diff

 		<string>com.apple.calaccessd</string>
 		<string>com.apple.controlcenter.remoteservice</string>
 		<string>com.apple.coreduetd.knowledge</string>
+		<string>com.apple.generativeexperiences.ExternalPartnerCredentialStorage</string>
 		<string>com.apple.generativeexperiences.ExternalProviderService</string>
 		<string>com.apple.generativeexperiences.ExternalProviderTCCManagingXPC</string>
 		<string>com.apple.itunescloudd.xpc</string>

```

### 🆕 AppStoreSnippetsUI

> `/System/Library/Snippets/UIPlugins/AppStoreSnippetsUI.bundle/AppStoreSnippetsUI`

- No entitlements *(yet)*

### 🆕 binaryArchive.g18p

> `/System/Library/VideoProcessors/SemanticStyleV1.bundle/binaryArchive.g18p`

- No entitlements *(yet)*

### 🆕 binaryArchive.g18p_a0

> `/System/Library/VideoProcessors/SemanticStyleV1.bundle/binaryArchive.g18p_a0`

- No entitlements *(yet)*
### AppStore

> `/private/var/staged_system_apps/AppStore.app/AppStore`

```diff

 		<string>com.apple.aa.identity.xpc</string>
 		<string>com.apple.servicesintelligenced</string>
 		<string>com.apple.amsondevicestoraged.xpc</string>
+		<string>com.apple.feedbackd.centralized-feedback</string>
 	</array>
 	<key>com.apple.security.exception.shared-preference.read-only</key>
 	<array>

```
### Music

> `/private/var/staged_system_apps/Music.app/Music`

```diff

 	<true/>
 	<key>com.apple.private.corewifi</key>
 	<true/>
+	<key>com.apple.private.feedback.drafting</key>
+	<true/>
 	<key>com.apple.private.hid.client.event-dispatch.internal</key>
 	<true/>
 	<key>com.apple.private.hsa-authentication-processing</key>

 	<array>
 		<string>/private/var/tmp/MediaCache</string>
 		<string>/private/var/staged_system_apps/</string>
+		<string>/private/var/mobile/Library/com.apple.PrivacyDisclosure/</string>
 	</array>
 	<key>com.apple.security.exception.files.home-relative-path.read-only</key>
 	<array>

 		<string>com.apple.linkd.registry</string>
 		<string>com.apple.musicd</string>
 		<string>com.apple.frontboard.systemappservices</string>
+		<string>com.apple.feedbackd.centralized-feedback</string>
 	</array>
 	<key>com.apple.security.exception.mach-register.global-name</key>
 	<array>

```
### RemindersSharingExtension

> `/private/var/staged_system_apps/Reminders.app/PlugIns/RemindersSharingExtension.appex/RemindersSharingExtension`

```diff

 	<true/>
 	<key>com.apple.private.feedback.drafting</key>
 	<true/>
+	<key>com.apple.private.remindd</key>
+	<array>
+		<string>store</string>
+	</array>
 	<key>com.apple.private.security.container-required</key>
 	<true/>
 	<key>com.apple.private.suggestions.contacts</key>

```
### RemindersWidgetExtension

> `/private/var/staged_system_apps/Reminders.app/PlugIns/RemindersWidgetExtension.appex/RemindersWidgetExtension`

```diff

 	</dict>
 	<key>com.apple.private.corerecents</key>
 	<true/>
+	<key>com.apple.private.remindd</key>
+	<array>
+		<string>store</string>
+	</array>
 	<key>com.apple.private.security.container-required</key>
 	<true/>
 	<key>com.apple.private.sessionkit.custom-platter-target</key>

```
### Shortcuts

> `/private/var/staged_system_apps/Shortcuts.app/Shortcuts`

```diff

 		<string>com.apple.findmy.findmylocate.locationservice</string>
 		<string>com.apple.findmy.findmylocate.settings</string>
 		<string>com.apple.frontboard.systemappservices</string>
+		<string>com.apple.generativeexperiences.ExternalPartnerCredentialStorage</string>
 		<string>com.apple.generativeexperiences.ExternalProviderService</string>
 		<string>com.apple.generativeexperiences.ExternalProviderTCCManagingXPC</string>
 		<string>com.apple.generativeexperiences.availabilityService</string>

```
### PowerUIAgent

> `/usr/libexec/PowerUIAgent`

```diff

 		<string>com.apple.gridDataServices</string>
 		<string>com.apple.powerui.chargingawarenessnotifications</string>
 	</array>
+	<key>com.apple.security.hardened-process</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations.soft-mode</key>
+	<true/>
 	<key>com.apple.security.iokit-user-client-class</key>
 	<array>
 		<string>AGXDeviceUserClient</string>

```
### dasd

> `/usr/libexec/dasd`

```diff

 		<string>Media.NowPlaying</string>
 		<string>CarPlay.Connected</string>
 		<string>Device.Activity.Prediction</string>
+		<string>Device.Wireless.WiFi</string>
+		<string>Device.Wireless.AirplaneMode</string>
+		<string>Device.Wireless.CellularAvailabilityStatus</string>
+		<string>Device.Wireless.ConnectivityContext</string>
+		<string>App.LocationActivity</string>
 	</array>
 	<key>com.apple.private.biome.read-write</key>
 	<array>

 				<string>App.InFocus</string>
 			</array>
 		</dict>
+		<key>DuetActivitySchedulerDataCollection</key>
+		<dict>
+			<key>Streams</key>
+			<array>
+				<string>App.InFocus</string>
+				<string>App.LocationActivity</string>
+			</array>
+		</dict>
 		<key>DuetActivitySchedulerWidgetRefresh</key>
 		<dict>
 			<key>Streams</key>

```
### diagnosticscheckupd

> `/usr/libexec/diagnosticscheckupd`

```diff

 	<true/>
 	<key>com.apple.application-identifier</key>
 	<string>com.apple.diagnosticscheckupd</string>
+	<key>com.apple.backlight.force_active_assertion</key>
+	<true/>
+	<key>com.apple.backlight.prevent_idle_assertion</key>
+	<true/>
 	<key>com.apple.developer.homekit</key>
 	<true/>
 	<key>com.apple.developer.pluginkit.provide-environment</key>
 	<true/>
+	<key>com.apple.idle-timer-services</key>
+	<true/>
 	<key>com.apple.mobileactivationd.device-identifiers</key>
 	<true/>
 	<key>com.apple.mobileactivationd.spi</key>

```
### hybridsearchd

> `/usr/libexec/hybridsearchd`

```diff

 				</dict>
 			</dict>
 		</dict>
+		<key>com.apple.GenerativeSearch.SiriRecapDonationStore</key>
+		<dict>
+			<key>Sets</key>
+			<dict>
+				<key>Cascade.CachedDocument</key>
+				<dict>
+					<key>mode</key>
+					<string>read-only</string>
+				</dict>
+				<key>Siri.ConversationRecap</key>
+				<dict>
+					<key>mode</key>
+					<string>read-only</string>
+				</dict>
+			</dict>
+		</dict>
 		<key>com.apple.GenerativeSearch.SiriTranscriptConversationDonationStore</key>
 		<dict>
 			<key>Sets</key>

 				<string>Reminder</string>
 				<string>SiriTranscript</string>
 				<string>SiriTranscriptConversation</string>
+				<string>SiriRecap</string>
 				<string>MailSearchHistory</string>
 				<string>Summary</string>
 				<string>WritingAssistantProfile</string>

```

### 🆕 memoryanalyticsd

> `/usr/libexec/memoryanalyticsd`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>com.apple.accounts.appleaccount.fullaccess</key>
	<true/>
	<key>com.apple.application-identifier</key>
	<string>com.apple.memoryanalyticsd</string>
	<key>com.apple.diagnosticpipeline.request</key>
	<true/>
	<key>com.apple.private.AuthorizationServices</key>
	<array>
		<string>system.preferences.nvram</string>
	</array>
	<key>com.apple.private.osanalytics.defaults.allow </key>
	<true/>
	<key>com.apple.runningboard.process-state</key>
	<true/>
	<key>com.apple.security.system-groups</key>
	<array>
		<string>systemgroup.com.apple.ReportMemoryException</string>
		<string>systemgroup.com.apple.osanalytics</string>
	</array>
	<key>com.apple.system-task-ports.read</key>
	<true/>
	<key>com.apple.trial.client</key>
	<array>
		<string>MEMORY_ANALYSIS_MODEL_LOADING</string>
	</array>
	<key>keychain-access-groups</key>
	<array>
		<string>appleaccount</string>
	</array>
</dict>
</plist>

```
### runningboardd

> `/usr/libexec/runningboardd`

```diff

 		<string>com.apple.runningboardd</string>
 		<string>com.apple.coreos.fast</string>
 	</array>
+	<key>com.apple.security.hardened-process</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations.soft-mode</key>
+	<true/>
 	<key>com.apple.spd.anypidmonitoring</key>
 	<true/>
 	<key>com.apple.tailspin.dump-output</key>

```
### spotlightknowledged.graph

> `/usr/libexec/spotlightknowledged.graph`

```diff

 					<key>mode</key>
 					<string>read-only</string>
 				</dict>
+				<key>Siri.ConversationRecap</key>
+				<dict>
+					<key>mode</key>
+					<string>read-only</string>
+				</dict>
 				<key>Siri.Transcript.Conversation</key>
 				<dict>
 					<key>mode</key>

```
### spotlightknowledged.updater

> `/usr/libexec/spotlightknowledged.updater`

```diff

 					<key>mode</key>
 					<string>read-only</string>
 				</dict>
+				<key>Siri.ConversationRecap</key>
+				<dict>
+					<key>mode</key>
+					<string>read-only</string>
+				</dict>
 				<key>Siri.Transcript.Conversation</key>
 				<dict>
 					<key>mode</key>

```
### tailspind

> `/usr/libexec/tailspind`

```diff

 	<true/>
 	<key>com.apple.private.stackshot</key>
 	<true/>
+	<key>com.apple.private.vfs.file-leases</key>
+	<true/>
 	<key>com.apple.security.exception.mach-lookup.global-name</key>
 	<array>
 		<string>com.apple.powerexperienced.powermitigationsmanager.service</string>

```
### terminusd

> `/usr/libexec/terminusd`

```diff

 		<string>net.link.generic.system.companion_sndbuf_limit</string>
 		<string>net.necp.drop_dest_level</string>
 	</array>
+	<key>com.apple.security.hardened-process</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations.soft-mode</key>
+	<true/>
 	<key>com.apple.security.iokit-user-client-class</key>
 	<array>
 		<string>AFKMemoryDescriptorManagerUserClient</string>

```
### textunderstandingd

> `/usr/libexec/textunderstandingd`

```diff

 		<string>kTCCServicePhotos</string>
 		<string>kTCCServiceCalendar</string>
 	</array>
+	<key>com.apple.private.tcc.manager.access.read</key>
+	<array>
+		<string>kTCCServiceSiriAccess</string>
+	</array>
 	<key>com.apple.privatecloudcompute.knownRateLimits</key>
 	<true/>
 	<key>com.apple.proactive.PersonalizationPortrait.TextUnderstanding</key>

```
### BTLEServer

> `/usr/sbin/BTLEServer`

```diff

 	<true/>
 	<key>com.apple.private.CallHistory.read-write</key>
 	<true/>
+	<key>com.apple.private.accessories.transport-client</key>
+	<true/>
 	<key>com.apple.private.corespeech.xpc</key>
 	<true/>
 	<key>com.apple.private.corespeechd.activation</key>

```


